---
tags: [observability, opentelemetry, otel, distributed-tracing, trace-context]
status: done
verified_at: 2026-10-09
category: "관측가능성(Observability)"
aliases: ["OpenTelemetry", "OTel", "분산 트레이싱", "Distributed Tracing", "Trace Context Propagation", "W3C traceparent"]
---

# OpenTelemetry와 분산 트레이싱

마이크로서비스에서 요청 하나가 여러 서비스를 거치면, 로그만으로는 "어디서 느려졌나"를 추적할 수 없다. **분산 트레이싱**이 요청의 전체 여정을 하나로 잇고, **OpenTelemetry(OTel)**가 그것을 벤더 중립 표준으로 수집한다.

## OpenTelemetry란

CNCF 프로젝트인 OpenTelemetry는 telemetry를 생성, 수집하고 내보내는 **벤더 중립 관측 프레임워크와 도구 모음**이다. traces, metrics와 logs를 다루고 context propagation으로 신호를 연결한다. 관측 데이터를 저장하고 질의하는 backend 자체는 아니다.

- **SDK/API**: 앱에 심는 계측 라이브러리
- **Collector**: 받고(receive) 가공하고(process) 내보내는(export) 중간 계층. 계측과 전송 목적지를 분리해 백엔드 교체 시 앱 계측 코드 변경을 줄인다
- **OTLP**: OTel의 표준 전송 프로토콜
- **Exporter**: Jaeger, Tempo, Prometheus, Datadog 등으로 송출

## Collector 도입과 이식 범위

부분 검증(2026-10-16): OpenTelemetry와 Collector 공식 개요를 대조했다. Collector는 필수 경유지가 아니다. 입문, 개발이나 소규모 환경에서는 SDK exporter로 백엔드에 직접 전송할 수 있다. 재시도, 배치, 암호화와 민감 데이터 필터링을 앱 밖에서 처리하려면 Collector 도입을 검토한다.

OpenTelemetry가 표준화하는 계측과 전송을 저장, 질의와 시각화까지 같은 것으로 보지 않는다. 저장과 시각화는 다른 도구의 책임이므로 백엔드를 교체할 때 대시보드와 경보의 이식 가능성은 별도로 확인한다(운영 판단). OTLP 수신 여부 외에도 필요한 신호와 속성이 도착하는지, 기존 질의와 경보를 새 백엔드에서 재현할 수 있는지 시험한다.

이 절은 Collector 선택과 백엔드 경계만 대조했다. 기존 SDK 예제와 AWS 설정의 재실행 검증은 하지 않았으며 기존 문서 검증일은 유지한다.

## Collector 업그레이드에서 구분할 회귀 조건

부분 검증(2026-11-04): Collector v0.163.0 공식 릴리스 노트와 연결된 이슈, v0.162.0과 v0.163.0의 `xhash` 소스를 대조했다. 다음은 해당 버전의 변경 범위이며, 다른 버전이나 배포판의 동작까지 보장하지 않는다.

| 대상 | v0.163.0의 변경 | 적용 시 확인할 것(검증 제안) |
|---|---|---|
| `xpdata/xhash` | 키, 문자열과 바이트에 길이 접두를 넣어 서로 다른 map이 같은 입력 바이트열로 인코딩되던 문제를 수정했다. 인코딩이 바뀌었으므로 버전 간 해시값 호환성을 가정할 수 없다 | 고정 해시 기대값의 실패와 데이터 의미의 회귀를 구분한다. 영속 키나 버전 간 동일성이 필요한 식별자로 쓰는 호출부가 있으면 용도를 재검토한다 |
| `exporterhelper` sending queue | `block_on_overflow`가 켜진 상태에서 큐 삽입을 기다리는 offer가 취소될 때 생기던 deadlock을 수정했다 | 정상 전송 외에 큐 포화, 대기 취소와 이후 큐 처리의 진행 여부를 확인한다 |
| traces와 profiles 배치 분할 | 크기를 초과한 span 또는 profile만 버리고 뒤따르는 항목까지 버리던 문제를 수정했다 | 초과 항목 뒤의 정상 항목이 남는지 확인한다. 초과 항목 자체의 보존을 기대하지 않는다 |
| `mdatagen` 기본값 생성 | `metadata.yaml`의 `sending_queue` 선언에 opt-in한 exporter에 queue/batch sender 기본값을 생성한다 | 이 선언을 생략한 exporter까지 기본 동작이 바뀌었다고 가정하지 않는다. 전체 저장소 감사용 opt-out 환경변수 경로는 별도로 구분한다 |

`Hash()`를 인자 없이 호출하거나 빈 map을 `MapHash`에 전달하면 v0.162.0과 v0.163.0 모두 16바이트 영값을 반환한다. 따라서 모든 입력의 결과가 바뀌었다고 일반화하지 않는다. v0.163.0의 패키지 설명은 `xhash`를 메모리 내 식별 키 용도로 한정하고, 결과의 영속 저장이나 업그레이드와 서로 다른 버전 사이의 동일성에 의존하지 않도록 안내한다.

해시 기대값만 새 값으로 교체하면 충돌 재현 조건이 사라졌는지 확인하지 못한다. 해당 이슈의 서로 다른 map 쌍을 회귀 입력으로 두고 해시값 갱신과 구분해 검사한다(검증 제안). 이는 해시 충돌 가능성 전체가 없어졌다는 뜻이 아니다.

큐 이슈에는 health endpoint가 응답하는 동안 큐와 전송 카운터가 멈춘 사례가 있다. 생존 확인과 전송 진행 확인을 나누는 근거로 사용하며, 여기서 실제 Collector를 실행하거나 재현 테스트를 수행한 것은 아니다. 기존 SDK와 AWS 설정은 이번 대조 범위에 포함하지 않아 문서 전체의 `verified_at`은 유지한다.

## Collector v0.165.0의 입력 한도와 설정 제거

부분 검증(2026-11-30): Collector v1.71.0/v0.165.0 공식 릴리스 노트(2026-11-06)를 대조했다. 릴리스 노트의 항목 범위이며 소스 코드 대조와 실행 재현은 하지 않았다.

| 대상 | v0.165.0의 변경 | 적용 시 확인할 것 |
|---|---|---|
| `configgrpc`, `confighttp`의 zstd 디코더(버그 수정) | zstd decoder window를 라이브러리 기본값 대신 gRPC는 설정한 최대 수신 메시지 크기(`max_recv_msg_size_mib`), HTTP는 `max_request_body_size`로 제한한다. 조작한 zstd header가 이 설정과 관계없이 큰 할당을 강제할 수 있던 문제다. gRPC는 메시지를 다 쓰는 즉시 decoder를 pool에 돌려준다 | 압축 해제 전 할당이 수신 한도에 묶일 뿐 Collector 전체 메모리 상한이 생긴 것은 아니므로 전체 메모리 보호는 따로 둔다(운영 판단). Window의 하한과 상한, 한 프로세스의 여러 receiver 한도가 함께 적용되는 방식은 릴리스 노트에 없으므로 해당 버전의 `configgrpc`, `confighttp` 문서에서 확인한다(검증 제안) |
| `confighttp`(breaking change) | deprecated 필드 `IdleConnTimeout`, `MaxIdleConns`, `MaxIdleConnsPerHost`, `DisableKeepAlives`를 제거했다. 릴리스 노트는 대체 필드를 적지 않는다 | 이 필드를 참조하는 custom component와 설정을 업그레이드 전에 찾고, 대체 설정은 연결된 PR과 해당 버전의 `confighttp` 문서에서 확인한다(검증 제안) |
| `pdata`(버그 수정) | AnyValue, ArrayValue, KeyValueList, KeyValue의 proto unmarshal에 재귀 깊이 한도 100을 넣어, 악의적으로 깊게 중첩한 payload의 stack overflow를 막는다 | 정상 producer가 이보다 깊게 중첩한 속성을 보내는지 확인한다(검증 제안) |
| `service`(개선) | 한 pipeline에서 batch processor와 exporterhelper batching을 함께 쓰면 시작 시 경고한다 | connector 너머와 exporterhelper batching을 감춘 exporter wrapper는 탐지하지 않으므로, 경고가 없다고 이중 배치가 없다고 보지 않는다 |

릴리스 노트에는 메모리 절감 수치가 없다. 업그레이드 효과는 실제 수신 한도와 트래픽에서 메모리 사용량을 측정해 판단한다(검증 제안). 기존 SDK와 AWS 설정은 이번 대조 범위가 아니어서 문서 전체의 `verified_at`은 유지한다.

## 트레이싱 모델 — Trace와 Span

- **Trace**: 요청 하나의 전체 여정.
- **Span**: 그 안의 한 작업(예: HTTP 핸들, DB 쿼리). `trace_id`, `span_id`, `parent_span_id`, 속성(attributes), 이벤트를 가진다.
- 스팬들이 부모-자식으로 **트리**를 이뤄 어디서 시간이 쓰였는지 보인다. 로그의 [[Correlation-ID|correlation/trace id]]가 이 trace_id와 연결되면 로그와 트레이스를 오갈 수 있다.

## 컨텍스트 전파 — 끊기면 트레이스가 깨진다

서비스 A가 B를 부를 때 **같은 trace에 속하도록 컨텍스트를 넘겨야** 한다. 표준은 **W3C Trace Context**의 `traceparent` 헤더다.

```
traceparent: 00-<32hex trace-id>-<16hex span-id>-<2hex flags>
```

전파 경로는 HTTP 헤더만이 아니다. **gRPC 메타데이터, 그리고 메시지 큐**까지 넘겨야 비동기 흐름이 안 끊긴다.

```typescript
// SQS 메시지로 trace context 전파 — 프로듀서가 inject, 컨슈머가 extract
import { propagation, context } from '@opentelemetry/api';
const outboundCarrier: Record<string, string> = {};
propagation.inject(context.active(), outboundCarrier);
// Object.entries(outboundCarrier) 전체를 SQS MessageAttributes에 담아 전송한다.

const inboundCarrier = Object.fromEntries(
  Object.entries(message.MessageAttributes ?? {}).flatMap(([key, value]) =>
    value.StringValue === undefined ? [] : [[key, value.StringValue]],
  ),
);
const extractedContext = propagation.extract(context.active(), inboundCarrier);
context.with(extractedContext, () => {
  // 이 범위에서 consumer span을 만들고 메시지를 처리한다.
});
```

`traceparent`만 고정하지 말고 `inject`가 생성한 모든 필드(예: `tracestate`, baggage)를 전송한다. `extract`가 반환한 Context 안에서 consumer span과 처리를 실행해야 부모 관계가 이어진다.

이 전파를 안 하면 프로듀서 → 큐 → 컨슈머가 **세 개의 끊긴 trace**로 보여 발주 자동화 같은 비동기 파이프라인을 추적할 수 없다. [[SQS]], [[MQ-Kafka-Consumer]]

## 계측 — 자동 vs 수동

- **자동 계측**: 코드 변경 없이 인기 라이브러리(HTTP, Express/Nest, pg, ioredis 등)를 패치해 스팬 자동 생성. `@opentelemetry/auto-instrumentations-node`.
- **수동 계측**: 비즈니스 로직 구간에 직접 스팬을 만들어 도메인 의미를 더한다.

```typescript
// NestJS/Node.js 부팅 시 SDK 기동
const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({ url: 'http://collector:4318/v1/traces' }),
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

## 샘플링 — 전부 저장할 수 없다

- **Head 기반**: trace 시작 시 보존 여부 결정. 싸지만 **드문 에러 trace를 놓칠 수 있다**.
- **Tail 기반**: trace가 끝난 뒤 Collector에서 결정 → **에러나 느린 trace만 골라 보존** 가능. 대신 버퍼링 비용.

## Kubernetes에서 Collector의 수집 범위를 나눈다

부분 검증(2026-10-09): Collector 설정과 Kubernetes 컴포넌트 공식 문서를 대조했다. EKS에도 수집 대상에 맞는 배치 방식을 선택하며, 모든 신호를 같은 형태로 배포할 필요는 없다.

| 수집 대상 | 배치와 확인 사항 |
|---|---|
| 노드의 컨테이너 로그 | `filelog` receiver는 DaemonSet 배치를 우선 검토한다. 로그 경로를 마운트해야 하며 일반 Deployment 하나로는 배치된 노드의 파일만 읽는다 |
| 클러스터 전체 상태 | `k8s_cluster` receiver는 클러스터 전체를 조회한다. 같은 수집 설정을 여러 replica나 모든 노드에서 실행하면 데이터가 중복된다 |

receiver, processor, exporter를 정의하는 것만으로 수집이 켜지지 않는다. `service.pipelines`의 `logs`, `metrics`, `traces`에 필요한 컴포넌트를 연결해야 한다. processor는 pipeline에 나열한 순서로 적용된다.

운영 점검 제안: Collector Pod의 정상 상태와 실제 수집 성공을 구분한다. 테스트 요청이나 로그 하나가 목적지에 도착하는지, 수집 대상 노드가 빠지거나 같은 데이터가 중복되지 않는지 확인한다. 고가용성을 위해 replica를 늘릴 때도 receiver의 수집 범위와 중복 방지 방식을 먼저 확인한다.

## 목적지별 pipeline과 AWS 인증을 분리한다

부분 검증(2026-10-14): Collector 설정과 ADOT의 Amazon Managed Service for Prometheus(AMP) 전송 문서를 대조했다. 같은 신호를 여러 팀에 보내되 필터가 다르면 `metrics/team`처럼 이름이 다른 pipeline으로 나눈다. 같은 receiver를 여러 pipeline에서 참조할 수 있으며, processor는 여러 pipeline에 참조돼도 pipeline마다 별도 인스턴스로 만들어진다.

예를 들어 개발팀에는 전체 지표, 운영팀에는 선택한 지표만 보내려면 후자의 pipeline에만 필터 processor를 둔다(설계 예시). 공통 수집 단계에서 데이터를 먼저 버리면 다른 목적지에도 보낼 수 없으므로 필터의 적용 위치를 확인한다.

AMP로 보내는 `prometheusremotewrite` exporter는 `auth.authenticator`에 `sigv4auth`를 연결해 요청에 AWS SigV4 서명을 한다. 인증 extension을 정의하는 것 외에 `service.extensions`에도 등록해야 활성화된다. HTTPS endpoint 지정만으로 SigV4 서명이 추가되지는 않는다. 전송 대상의 리전과 인증 구성을 함께 맞춘다.

검증 제안: 목적지마다 필요한 지표가 도착하고 제외할 지표는 빠지는지 확인한다. Collector 실행, 인증 성공과 지표 수신을 별도 단계로 본다. 배포판에 필요한 컴포넌트가 포함됐는지도 확인하며, 이 절은 실제 배포 시험 결과가 아니다.

## 흔한 함정

- **컨텍스트 전파 누락**(특히 비동기 큐) → trace가 끊김
- 고카디널리티 속성 남발 → 저장 비용 폭발([[Cardinality|카디널리티 관리]])
- 과한 샘플링으로 에러 trace 유실 → tail 샘플링 고려
- Collector 장애로 수집이 중단될 수 있음. agent와 gateway 분리를 검토하되, 클러스터 전체를 수집하는 receiver는 단순 복제로 중복을 만들지 않도록 배치

## 면접 체크포인트

- OTel이 세 신호를 통합하고 벤더 중립인 점, Collector가 앱과 백엔드를 분리하는 이유
- Trace/Span 구조와 trace_id가 로그 correlation id와 연결되는 방식
- W3C `traceparent` 전파, 특히 메시지 큐로 전파해 비동기 trace를 잇는 법
- 자동 vs 수동 계측, head vs tail 샘플링의 트레이드오프
- 컨텍스트 전파 누락이 trace를 깨뜨리는 시나리오

## 출처

- [Collector v1.69.0/v0.163.0 릴리스 노트 — OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.163.0) — 2026-11-04, 해시 변경, 큐 취소, 배치 분할과 기본값 생성 범위 확인
- [Collector v1.71.0/v0.165.0 릴리스 노트 — OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.165.0) — 릴리스 2026-11-06, zstd decoder window 상한, `confighttp` 필드 제거, `pdata` 재귀 깊이 한도와 배치 병용 경고 확인
- [Collector v0.162.0 xhash 구현 — OpenTelemetry](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.162.0/pdata/xpdata/xhash/hash.go) — 인자 없는 Hash와 빈 MapHash의 반환값
- [Collector v0.163.0 xhash 구현과 사용 제약 — OpenTelemetry](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector/v0.163.0/pdata/xpdata/xhash/hash.go) — 길이 접두 인코딩, 빈 입력 예외와 버전 간 해시값 안정성의 경계
- [xhash.MapHash returns the same hash for different maps — OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector/issues/16048) — map 인코딩 경계와 충돌 재현 입력
- [Sending queue can deadlock when blocked offers are canceled — OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector/issues/15700) — 취소 경로와 health 응답 중 전송 정지 사례
- [OpenTelemetry 공식 문서 — Collector](https://opentelemetry.io/docs/collector/)
- [AWS Distro for OpenTelemetry 공식 문서 — Prometheus Remote Write Exporter Advanced Configurations for AMP](https://aws-otel.github.io/docs/getting-started/advanced-prometheus-remote-write-configurations/)
- [OpenTelemetry 공식 문서 — Configuration](https://opentelemetry.io/docs/collector/configuration/)
- [OpenTelemetry 공식 문서 — Important Components for Kubernetes](https://opentelemetry.io/docs/platforms/kubernetes/collector/components/)
- [OpenTelemetry 공식 문서 — Concepts, Instrumentation](https://opentelemetry.io/docs/)
- [OpenTelemetry 공식 문서 — What is OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/)
- [OpenTelemetry, Context Propagators API](https://opentelemetry.io/docs/specs/otel/context/api-propagators/)
- [W3C Trace Context 명세](https://www.w3.org/TR/trace-context/)
- [Dowon Lee 강사 — Observability를 위한 기술 스택](https://www.inflearn.com/courses/lecture?courseId=332731&unitId=290736)

## 관련 문서

- [[Correlation-ID|Correlation ID / Trace ID (로그 상관)]]
- [[Application-Performance-Monitoring|APM (OTel, P95/P99)]]
- [[SLI-SLO|SLI/SLO (지연 SLI는 trace에서)]]
- [[Logs-vs-Metrics|로그 vs 메트릭 vs 추적]]
- [[SQS|SQS (메시지 속성으로 trace 전파)]]
- [[Structured-Logging|구조화 로깅]]
