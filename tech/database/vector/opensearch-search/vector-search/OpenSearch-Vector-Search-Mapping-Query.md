---
tags: [database, opensearch, vector, embedding, knn, hnsw, onnx]
status: done
verified_at: 2026-11-30
category: "데이터&저장소(Data&Storage)"
---

# OpenSearch 벡터 검색 — knn_vector mapping, query와 filter

## `knn_vector` mapping 계약

```json
PUT posts-vector-v1
{
  "settings": {"index": {"knn": true}},
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "post_id": {"type": "keyword"},
      "status": {"type": "keyword"},
      "content": {"type": "text"},
      "embedding": {
        "type": "knn_vector",
        "dimension": 3,
        "space_type": "cosinesimil",
        "method": {"name": "hnsw", "engine": "faiss"}
      },
      "source_version": {"type": "long"},
      "embedding_model_version": {"type": "keyword"}
    }
  }
}
```

`3`은 실행 가능한 예시 차원이다. 실제 `dimension`, vector element type, `space_type`, method와 engine은 index 생성 전에 model과 workload에 맞게 고정한다.

- Document와 query vector의 dimension이 mapping과 정확히 같아야 한다.
- Cosine, L2, inner product 중 model 학습과 normalization 방식에 맞는 공간을 선택한다. OpenSearch의 `l2`는 제곱 유클리드 거리를 사용하므로 일반 유클리드 거리와 순위는 같아도 raw distance는 다르다.
- HNSW의 `m`, `ef_construction`, `ef_search`는 recall, build 비용, memory와 latency를 함께 바꾼다.
- 새 index에서는 deprecated된 NMSLIB를 피하고 Lucene HNSW와 Faiss HNSW 또는 IVF를 workload로 비교한다. IVF는 training이 필요하고 method, space와 engine 조합은 version별 지원표를 확인한다.
- `in_memory`와 `on_disk`, compression은 latency, recall, memory와 storage를 benchmark해 선택한다.
- Vector index의 memory 경로는 engine별로 다르다. Faiss와 NMSLIB index는 native library memory와 k-NN cache를 사용하고 circuit breaker의 영향을 받는다. Lucene engine은 Lucene segment와 OS page cache 경로를 사용하므로 모든 vector index를 native cache 모델로 설명하면 안 된다. Engine별 heap, native memory, page cache와 disk 지표를 분리한다.
- Dimension, space, engine과 build parameter를 바꿀 때는 새 index를 만들고 backfill한 뒤 alias를 전환한다.

## 실험 엔진 SVS의 적용 경계

2026-10-09에 확인한 k-NN 저장소 `main`의 SVS는 sandbox 엔진이다. 기본 빌드와 릴리스 빌드는 sandbox를 포함하지 않으며, 실험하려면 `-Pknn.sandbox.enabled=true`로 빌드해야 한다. 저장소에 코드가 있다는 사실을 설치된 배포판이나 Amazon OpenSearch Service의 지원으로 해석하지 않는다.

- Mapping은 `engine: "svs"`, method는 `svs_vamana`를 사용한다. Vamana 그래프에 `flat`, `sq`, `lvq`, `leanvec` encoder를 조합하며, LeanVec은 차원 축소를 포함한다.
- 확인한 OpenSearch 통합 구현은 x86-64 Linux 전용이다. LVQ와 LeanVec은 Intel AVX-512가 필요하다. Mapping 검증 node만 조건을 만족하고 실제 data node는 만족하지 않으면 index build가 실패할 수 있으므로 node별 CPU 조건을 확인한다.
- Nested field는 아직 지원하지 않는다. 기존 HNSW index의 기능이 그대로 제공된다고 가정하지 않고 필요한 filter, query와 update/delete workload를 별도로 검증한다.

엔진 비교 시 같은 dataset, query set과 목표 `Recall@k`를 고정하고 QPS, p99, index memory와 build 비용을 함께 측정한다. 발표의 배수 개선을 다른 CPU나 데이터의 기대 성능으로 옮기지 않는다. 여기서는 빌드와 기능 경계를 문서로 대조했으며 실제 성능을 재현한 것은 아니다.

## GPU 원격 index build

OpenSearch는 segment flush와 merge 때의 vector index 생성을 GPU에서 도는 별도 remote index build service로 보낼 수 있다. 새 데이터가 많아 재색인이 잦으면 index 생성이 query를 처리하는 CPU와 겹친다는 점이 계기로 거론되며(소개 대담의 설명), 공식 문서는 GPU로 build 시간과 비용을 줄이는 기능으로 설명한다.

- **버전:** 3.0에서 experimental 기능(운영 환경 비권장)으로 들어왔고 FP32만 지원했다. 3.1 문서부터 experimental 경고가 없다. 3.2부터 FP16, byte와 binary vector와 모든 압축 수준이 더해졌다. 아래 설정 이름도 3.0과 다르다(3.0은 `knn.feature.remote_index_build.enabled`, `knn.remote_index_build.vector_repo`, `knn.remote_index_build.client.endpoint`, `index.knn.remote_index_build.size_threshold`를 썼고 index 설정 기본값도 `false`였다). 이하는 2026-11-30에 확인한 최신 문서 기준이다.
- **대상:** Faiss engine의 `hnsw` method만 지원한다. 기본 FP32 vector, 모든 압축 수준(`2x`, `8x`, `16x`, `32x`)의 FP16, byte와 binary vector, `1x`와 `16x`의 `half_float` vector를 지원한다. `bf16` encoder로 양자화한 index는 항상 local에서 만든다. Vector field는 64차원 이상이어야 한다.
- **구성 요소:** 원격 build service(`remote-vector-index-builder`)와 vector를 주고받을 등록된 repository가 필요하다. Repository는 Amazon S3만 지원한다. 사용자 안내는 CUDA Toolkit과 Docker가 설치된 NVIDIA GPU 장비에서 service container를 띄우고, 그 장비에 S3 읽기와 쓰기 권한을 주는 구성을 예로 든다.
- **설정:** cluster 설정 `knn.remote_index_build.enabled`(기본 `false`)와 index 설정 `index.knn.remote_index_build.enabled`(기본 `true`)가 모두 `true`여야 한다. `knn.remote_index_build.repository`에 repository 이름을, `knn.remote_index_build.service.endpoint`에 service 주소를 넣는다.
- **크기 조건:** Segment가 `index.knn.remote_index_build.size.min`(기본 `50mb`) 이상이어야 하며 더 작은 segment는 local에서 만든다. `knn.remote_index_build.size.max`(기본 `0`, 상한 없음)가 0이 아니면 그 이하여야 한다. 기능을 켰다고 모든 build가 GPU로 간다고 가정하지 않는다.
- **시간 제한:** Client는 `knn.remote_index_build.poll.interval`(기본 `5s`)마다 작업 상태를 묻고, `knn.remote_index_build.client.timeout`(기본 `60m`) 안에 끝나지 않으면 local CPU에서 index를 만든다.

시간 초과가 아닌 service 오류나 S3 권한 오류에서도 local로 대체하는지는 확인한 문서에 없다. 도입 전에는 service 장애와 S3 권한 오류를 일부러 일으켜 index build 결과와 query 영향을 확인하고, GPU 장비와 S3 전송 비용을 CPU node 증설과 같은 recall과 build 시간 기준으로 비교한다(적용 판단). 여기서는 설정과 지원 범위를 문서로 대조했고 실제 build를 실행하지 않았다.

## Query와 filter

```json
GET posts-vector-v1/_search
{
  "size": 10,
  "query": {
    "knn": {
      "embedding": {
        "vector": [0.12, -0.03, 0.44],
        "k": 100,
        "filter": {"term": {"status": "PUBLISHED"}}
      }
    }
  }
}
```

예시 vector의 세 값은 mapping dimension과 일치한다.

- `size`는 최종 hit 수, `k`는 vector candidate 수다. 둘을 명시하고 `k >= size`에서 시작해 recall과 latency를 함께 측정한다.
- Restrictive filter를 ANN 결과 뒤에 적용하면 `k`보다 적은 결과가 나올 수 있다. Engine과 version이 지원하는 efficient k-NN filter를 우선 검토한다.
- Scoring script filter는 먼저 후보를 필터링한 뒤 `knn_score`로 전수 비교하는 exact k-NN이다. 작은 후보군과 ANN `Recall@k`의 ground truth에는 유용하지만 의미적 관련도까지 정확하다는 뜻은 아니며 Serverless에서는 script 지원 범위를 별도로 확인한다.
- `k`, `ef_search`, oversampling과 rescore를 높이면 recall이 좋아질 수 있지만 latency와 CPU가 늘어난다.
- 가장 가까운 결과도 관련 없을 수 있으므로 `min_score`, 최대 거리, domain filter 또는 hybrid fallback을 검토한다.
- Lexical score와 vector score는 scale이 다르다. 결합 방식과 평가 절차는 [[OpenSearch-Hybrid-Search|하이브리드 검색]]에서 다룬다.

평가는 ANN의 `Recall@k`, 검색 관련도의 `nDCG@k`나 `Precision@k`, 운영 성능의 p95와 p99를 분리한다. Exact k-NN을 ANN ground truth로 삼고 BM25 only, vector only, hybrid를 같은 query set에서 비교한다.

## 출처

- [Amazon OpenSearch 시맨틱 검색과 하이브리드 검색 — YouTube](https://www.youtube.com/watch?v=mX6XNgbW_kE)
- [AWS Documentation, Semantic search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/semantic-search.html), [OpenSearch Documentation, Semantic field](https://docs.opensearch.org/latest/mappings/supported-field-types/semantic/)
- [AWS Documentation, Serverless vector search](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- [OpenSearch 기반 검색엔진과 벡터 검색 프로젝트 — YouTube](https://www.youtube.com/watch?v=CoLQ9ZCFNaY)
- [OpenSearch Documentation, k-NN vector field](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/)
- [OpenSearch Documentation, k-NN query](https://docs.opensearch.org/latest/query-dsl/specialized/k-nn/index/)
- [OpenSearch Documentation, Vector search techniques](https://docs.opensearch.org/latest/vector-search/vector-search-techniques/index/)
- [OpenSearch Documentation, Filtering vector search](https://docs.opensearch.org/latest/vector-search/filter-search-knn/index/)
- [OpenSearch Documentation, k-NN API and stats](https://docs.opensearch.org/latest/vector-search/api/knn/)
- [OpenSearch Documentation, Methods and engines](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-methods-engines/), [OpenSearch Documentation, Vector spaces](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-spaces/), [OpenSearch Documentation, Vector search settings](https://docs.opensearch.org/latest/vector-search/settings/)
- [OpenSearch Documentation, Disk-based vector search](https://docs.opensearch.org/latest/vector-search/optimizing-storage/disk-based-vector-search/)
- [The k-NN Sandbox — OpenSearch Project](https://github.com/opensearch-project/k-NN/blob/main/sandbox/README.md)
- [SVS sandbox tenant — OpenSearch Project](https://github.com/opensearch-project/k-NN/blob/main/sandbox/svs/README.md)
- [OpenSearch Documentation, Building vector indexes remotely using GPUs](https://docs.opensearch.org/latest/vector-search/remote-index-build/)
- [OpenSearch 3.0 Documentation, Remote index build](https://docs.opensearch.org/3.0/vector-search/remote-index-build/), [OpenSearch 3.1 Documentation, Remote index build](https://docs.opensearch.org/3.1/vector-search/remote-index-build/), [OpenSearch 3.2 Documentation, Remote index build](https://docs.opensearch.org/3.2/vector-search/remote-index-build/)
- [Remote Vector Index Builder User Guide — OpenSearch Project](https://github.com/opensearch-project/remote-vector-index-builder/blob/main/USER_GUIDE.md)
- [Choosing a vector database for AI search — OpenSearch YouTube](https://www.youtube.com/watch?v=UZLqdg-LT-A) — 2026-11-17 업로드, 2026-11-30 음성 인식 전사 확인. GPU 원격 build 절의 계기이며 설정과 지원 범위는 공식 문서와 대조했다. 대담의 시장 평가와 다운로드, 기여자 수치는 대조하지 않아 쓰지 않았다.

## 관련 문서

- [[OpenSearch-Vector-Search|OpenSearch 벡터 검색과 임베딩 파이프라인]]
- [[OpenSearch-Vector-Search-Projection|검색 방식 선택, source of truth와 index 배치]]
- [[OpenSearch-Vector-Search-Embedding-Operations|embedding contract, inference와 model 교체]]
- [[OpenSearch-Hybrid-Search|OpenSearch 하이브리드 검색과 점수 결합]]
