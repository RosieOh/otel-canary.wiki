# SDK 어댑터

SDK마다 초기화하는 방법이 달라서, 그 차이를 어댑터 하나에 가둡니다. 어댑터는 "초기화 → span 하나 → flush"만 합니다. SDK API가 바뀌어도 고칠 곳이 적어야 하기 때문입니다.

자세한 조사 기록(설치본 소스를 읽은 결과, 실측, 내부 결합 목록)은 저장소의 [docs/adapters.md](https://github.com/RosieOh/otel-canary/blob/main/docs/adapters.md)에 있습니다.

## 한눈에 보기

| SDK | 어댑터가 하는 일 | 전송 | 수신기가 기대하는 경로 | 확인하는 헤더 |
|---|---|---|---|---|
| arize-phoenix-otel | `register(endpoint=..., headers=..., batch=False)` 후 span, `force_flush()` | HTTP, gRPC | `/v1/traces` | `authorization` |
| langfuse | 가짜 키로 `Langfuse(base_url=...)` 후 `start_as_current_observation()`, `flush()` | HTTP | `/api/public/otel/v1/traces` | `authorization` |
| traceloop-sdk | `Traceloop.init(api_endpoint=..., telemetry_enabled=False)` 후 `@workflow` 함수 호출 | HTTP, gRPC | `/v1/traces` | `authorization` |
| logfire | 가짜 토큰으로 `configure(advanced=AdvancedOptions(base_url=...))` 후 `logfire.span()` | HTTP | `/v1/traces` | `authorization` |
| weave | 비공개 `_setup_conversation_tracing()` + `WF_TRACE_SERVER_URL` | HTTP | `/agents/otel/v1/traces` | `project_id` |

어느 어댑터도 계정이나 외부 네트워크가 필요 없습니다.

## SDK별 메모

### arize-phoenix-otel

- gRPC 셀은 `protocol="grpc"`로 수신기 주소를 줍니다. HTTP 셀은 `<수신기>/v1/traces`를 줍니다.
- 기본 전송 방식이 gRPC라서, HTTP 버그(#16547)는 HTTP 주소를 명시해야 재현됩니다.
- 수정된 0.17.2도 `exporter._client._headers`라는 내부 속성을 읽습니다. 다음 리팩터링에서 또 깨질 수 있는 곳입니다 ([#10 정적 결합 스캔](https://github.com/RosieOh/otel-canary/issues/10)).

### langfuse

- v4에서 `start_as_current_span`이 `start_as_current_observation`으로 이름이 바뀌어서 둘 다 찾습니다.
- OTel 공개 인자만 씁니다. 1.45에서도 PASS였고, 지금 매트릭스에서 네 열 모두 PASS인 유일한 SDK입니다.

### traceloop-sdk

- 주소의 스킴으로 exporter를 고릅니다. `http://`는 HTTP(`/v1/traces` 자동 추가), `grpc://`는 gRPC입니다. 그래서 gRPC 셀은 주소의 `http://`를 `grpc://`로 바꿉니다.
- `telemetry_enabled=False`가 없으면 사용 통계를 외부 서비스로 보냅니다.
- 0.62.3은 깨끗한 환경에서 import부터 실패합니다: [OpenLLMetry #4526·#4527](OpenLLMetry-4526)

### logfire

- **실제 전송 경로를 테스트합니다.** Logfire에는 진입점이 두 개 있습니다.
  - 표준 OTLP 환경변수 경로: 기본 `OTLPSpanExporter`만 거칩니다.
  - 자사 백엔드로 보내는 경로(`AdvancedOptions(base_url=...)`): 크기 검사 exporter, 커스텀 `requests.Session`(`OTLPExporterHttpSession`), gzip, 재시도를 모두 거칩니다.
  
  사용자가 실제로 쓰는 건 두 번째라 어댑터도 그쪽을 씁니다. 첫 번째로만 테스트하면 [Logfire #2497](Logfire-2497) 같은 문제를 원천적으로 볼 수 없습니다.
- 토큰 확인 스레드가 `GET /v1/info`를 부릅니다. 수신기가 `{}`를 돌려주면 스레드에서 `KeyError`가 나서, 그럴듯한 JSON을 돌려주도록 `get_responses`에 넣어 두었습니다.

### weave

- 공개 진입점 `weave.init()`은 W&B 계정과 서버 통신을 거친 뒤에 exporter를 만듭니다. 그래서 그 안에서 exporter를 만드는 비공개 함수를 직접 부릅니다.
- 비공개 함수라 예고 없이 바뀔 수 있습니다. Weave 셀이 FAIL이면 **함수가 옮겨졌는지부터** 확인해야 합니다.
- exporter의 `_session`, `_certificate_file`을 읽습니다. 그래서 1.45를 강제하면 깨지고, `<1.45` 상한이 필요합니다.

## 어댑터 추가하기

1. **조사**: 설치본 소스를 읽고 로컬로 보내는 방법, 전송 방식, 계정 필요 여부, OTel 내부 속성을 쓰는지 정리합니다. SDK가 실제로 쓰는 전송 경로가 무엇인지가 가장 중요합니다.
2. **어댑터 파일**: `src/otel_canary/adapters/adapter_<이름>.py`에 `run(endpoint, transport)`를 씁니다. 표준 라이브러리와 그 SDK만 import합니다. 실패하면 예외를 그대로 던집니다.

   ```python
   def run(endpoint: str, transport: str) -> None:
       from my_sdk import init

       tracer_provider = init(endpoint=f"{endpoint}/v1/traces", headers={"authorization": "Bearer otel-canary"})
       with tracer_provider.get_tracer("otel-canary").start_as_current_span("smoke"):
           pass
       tracer_provider.force_flush()
   ```

3. **기대치**: `adapters/__init__.py`의 `ADAPTERS`에 `AdapterSpec`을 추가합니다. 전송 방식, 기대 경로, 확인할 헤더, 부수 GET 요청에 돌려줄 JSON을 적습니다.
4. **골든 케이스**: 답을 아는 셀(동작하는 버전의 PASS, 가능하면 알려진 FAIL)을 `tests/test_golden.py`에 넣고 `uv run pytest -m integration`을 돌립니다.
5. 다음 날부터 `plan`이 자동으로 매트릭스에 넣습니다.

추가 후보(mlflow-tracing, lmnr, agentops, arize-otel, LiteLLM OTel 콜백, OpenInference 계측기)는 [#12](https://github.com/RosieOh/otel-canary/issues/12)에 있습니다.
