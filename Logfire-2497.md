# Logfire #2497: OTel 1.45가 재시도를 우회하는 문제

정상일 때는 아무 문제가 없고, 서버가 잠깐 죽었을 때만 데이터가 사라지는 회귀입니다. 예외도 나지 않아서 가장 발견하기 어려운 종류입니다.

**이슈 해결 · 5.2.0으로 배포** (제안한 방향의 [#2503](https://github.com/pydantic/logfire/pull/2503)) · Python · 장애 주입 실험

[이슈 #2497](https://github.com/pydantic/logfire/issues/2497) · 원인이 된 OTel 변경 [opentelemetry-python#5389](https://github.com/open-telemetry/opentelemetry-python/pull/5389)

## 한 줄 요약

| | |
|---|---|
| **문제** | OTel 1.45에서는 수집 서버가 잠깐 죽었을 때 Logfire가 span을 잃어버립니다. 1.44에서는 디스크에 두었다가 서버가 살아나면 다시 보냈습니다. |
| **원인** | 1.45의 전송 계층은 세션의 `post()`가 아니라 `request()`를 부릅니다. Logfire는 재시도와 디스크 재시도를 `post()`에만 걸어 두었습니다. |
| **한 일** | 장애 주입 실험으로 확인하고, Logfire가 OTel 상한을 올릴 때 참고하도록 이슈로 알렸습니다. |
| **영향** | 지금은 logfire가 `<1.45` 상한을 두고 있어서 사용자에게 당장 영향은 없습니다. 상한을 올리는 순간 드러납니다. |
| **이후** | 2026-10-02 다른 기여자가 이슈에서 제안한 방향(`request()`로 오는 POST도 재시도 경로로 보내기)대로 고치는 [#2503](https://github.com/pydantic/logfire/pull/2503)을 올렸습니다. 다른 회사 저장소(traide-core-python)는 OTel 1.45 업그레이드를 미루는 근거로 이 이슈를 링크했습니다. OTel 1.45.1(2026-10-06)에서도 재현되고 #2503이 이를 고친다는 것을 확인해 [이슈에 공유](https://github.com/pydantic/logfire/issues/2497#issuecomment-6029190023)했습니다. 2026-10-10에 메인테이너 alexmojaki가 #2503을 머지하고 이 이슈를 닫았습니다. 5.2 릴리스용 백포트가 진행 중입니다. |

## 먼저 알아둘 개념

| 용어 | 설명 |
|---|---|
| **Pydantic Logfire** | Pydantic 팀이 만든 관측성 플랫폼입니다. Python SDK는 OTel 위에 만들어져 있고, 자사 백엔드로 보낼 때 자체 exporter와 세션을 씁니다. |
| **`OTLPExporterHttpSession`** | Logfire가 만든 `requests.Session`의 하위 클래스입니다. `post()`에서 전송이 실패하면 1초 뒤 한 번 더 시도하고, 그래도 실패하면 배치를 `DiskRetryer`에 넘깁니다. |
| **`DiskRetryer`** | 실패한 배치를 디스크에 저장해 두고 백그라운드에서 다시 보냅니다. 수집 서버가 잠깐 죽어도 데이터를 잃지 않게 해 줍니다. |
| **버전 상한** | logfire 5.1.1은 `opentelemetry-sdk<1.45.0`을 요구합니다. OTel 새 버전이 나오면 확인한 뒤 상한을 올려 왔습니다 ([#2042](https://github.com/pydantic/logfire/pull/2042)에서 1.43 허용, [#2094](https://github.com/pydantic/logfire/pull/2094)에서 1.44 지원). |
| **장애 주입** | 테스트용 서버가 일부러 일정 시간 오류를 돌려주게 해서, 실패할 때만 도는 코드를 실행해 보는 방법입니다. |

## 어떻게 찾았나

otel-canary의 force 열(SDK 상한 무시)을 만들면서 Logfire의 상한이 여전히 필요한지 확인했습니다.

| 단계 | 한 일 | 결과 | 그때의 판단 |
|---|---|---|---|
| 1 | logfire 5.1.1 × OTel 1.45 강제 설치 | `ModuleNotFoundError: No module named 'requests'` | 5.1.1은 `requests`를 선언하지 않았고, 1.45는 더 이상 `requests`를 끌고 오지 않음 |
| 2 | `requests`를 추가로 설치하고 다시 실행 | 정상 경로 스모크 **PASS** | "Logfire main은 이미 `requests`를 선언했으니(`logfire-sdk`), 상한만 올려도 되겠다" |
| 3 | 1.45의 전송 코드와 Logfire의 세션 코드를 나란히 읽음 | 1.45는 `session.request()`를 부르고, Logfire의 재시도는 `post()`에만 있음 | "실패할 때 재시도가 우회될 것 같다" |
| 4 | 수신기가 처음 15초 동안 503을 돌려주는 장애 주입 | 1.44는 20~26초에 도착, **1.45는 유실** | **상한은 필요하다**. 2단계의 판단이 틀림 |

2단계에서 멈췄다면 "상한을 올려도 된다"는 틀린 제안을 할 뻔했습니다. Logfire는 전송을 자체 세션으로 감싸고 있어서, 정상 경로만이 아니라 실패 경로도 봐야 했습니다.

## 원인

### OTel 1.44: 재시도가 동작한다

```mermaid
sequenceDiagram
    participant E as OTLPSpanExporter
    participant S as Logfire 세션
    participant D as DiskRetryer
    participant B as 수집 서버 (503 중)
    E->>S: session.post()
    S->>B: POST
    B-->>S: 503
    S->>B: 1초 뒤 한 번 더
    B-->>S: 503
    S->>D: 실패한 배치를 디스크에 저장
    Note over D,B: 장애가 끝난 뒤
    D->>B: 다시 보냄 (20~26초에 도착)
```

### OTel 1.45: 재시도를 건너뛴다

```mermaid
sequenceDiagram
    participant E as OTLPSpanExporter
    participant C as _OTLPHTTPClient
    participant T as RequestsHTTPTransport
    participant S as Logfire 세션
    participant B as 수집 서버 (503 중)
    loop OTel 자체 재시도, 약 8초
        E->>C: export
        C->>T: send
        T->>S: session.request(method=POST)
        S->>B: POST (타임아웃 분할만 적용)
        B-->>S: 503
    end
    Note over E,B: 포기. DiskRetryer에 가지 않아 span 유실
```

1.45에서 `OTLPSpanExporter`에 세션을 넘기면, 그 세션은 `RequestsHTTPTransport`로 감싸집니다. 이 전송 계층은 `session.post(...)`가 아니라 `session.request(method=..., url=..., ...)`로 보냅니다 (`opentelemetry/exporter/http/transport/_requests.py`). 그런데 Logfire의 `OTLPExporterHttpSession`은 재시도와 `DiskRetryer` 넘기기를 `post()`에서만 하고, `request()`에서는 타임아웃만 나눠 적용합니다.

결과적으로 1.45에서는 전송 실패가 Logfire의 재시도 장치를 한 번도 거치지 않습니다. OTel exporter 자체의 재시도는 약 8초 안에 포기하니, 15초짜리 장애도 넘기지 못합니다.

Logfire `main`의 `logfire-sdk/logfire/_internal/exporters/otlp.py`도 여전히 `post()`에서만 재시도해서, 상한을 올리면 같은 일이 생깁니다.

## 실험

| OTel | 실제로 일어난 일 | span |
|---|---|---|
| 1.44.0 | 배치가 `DiskRetryer`로 넘어감 (`Currently retrying 1 failed export(s)`) | 장애가 끝난 뒤 **20~26초에 도착** (여러 번 실행) |
| 1.45.0 (uv override로 강제, `requests` 추가) | exporter 자체 재시도가 약 8초 만에 포기 (`Failed to export spans batch due to timeout, max retries or shutdown`) | **도착하지 않음** |

실험에서 조심한 점:

- **실제 전송 경로를 썼습니다.** `send_to_logfire`와 `AdvancedOptions(base_url=...)`로 Logfire가 자사 백엔드로 보낼 때와 같은 exporter와 세션을 거치게 했습니다. 표준 OTLP 환경변수 경로로 보내면 Logfire 세션을 아예 거치지 않아서 이 문제를 볼 수 없습니다.
- **변수를 하나만 바꿨습니다.** 1.45에서는 `requests`를 따로 설치해서, import 실패와 재시도 문제가 섞이지 않게 했습니다.
- **여러 번 돌렸습니다.** 1.44의 도착 시간은 실행마다 20~26초로 달랐습니다. 한 번의 결과로 판단하지 않았습니다.
- **충분히 기다렸습니다.** 디스크 재시도는 백그라운드에서 간격을 두고 돌기 때문에, 최대 75초까지 도착을 기다렸습니다.
- 토큰 확인 요청(`GET /v1/info`)에는 그럴듯한 JSON을 돌려줘서, 그 스레드의 오류가 결과에 섞이지 않게 했습니다.

<details>
<summary>이슈에 첨부한 스크립트</summary>

```python
import http.server, json, threading, time
import logfire

OUTAGE_SECONDS = 15
start = time.time()
delivered = []

class Handler(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        self.rfile.read(int(self.headers.get("Content-Length", 0)))
        down = time.time() - start < OUTAGE_SECONDS
        if not down:
            delivered.append(round(time.time() - start, 1))
        self.send_response(503 if down else 200)
        self.end_headers()

    def do_GET(self):  # token check
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(json.dumps({"project_name": "p", "project_url": "http://localhost"}).encode())

    def log_message(self, *args):
        pass

server = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Handler)
threading.Thread(target=server.serve_forever, daemon=True).start()

logfire.configure(token="pylf_v1_us_test", console=False,
                  advanced=logfire.AdvancedOptions(base_url=f"http://127.0.0.1:{server.server_port}"))
with logfire.span("smoke"):
    pass
logfire.force_flush(timeout_millis=12_000)

while time.time() - start < 75 and not delivered:
    time.sleep(1)
print("delivered at", delivered[0] if delivered else None)
```

</details>

## OTel 1.45.1에서 다시 확인 (2026-10-07)

1.45.1은 HTTP 전송 기본값을 `requests`로 되돌렸습니다([#5714](https://github.com/open-telemetry/opentelemetry-python/pull/5714)). 이름만 보면 1.44처럼 돌아간 것 같지만, 넘겨받은 세션은 여전히 `RequestsHTTPTransport`로 감싸서 `session.request()`로 부릅니다(`_requests.py`). 그래서 같은 장애 주입 실험을 다시 돌렸습니다 (각 2회).

| 조합 | 결과 |
|---|---|
| logfire 5.1.1 + OTel 1.44.0 | `DiskRetryer`로 넘어가 21~22초에 도착 |
| Logfire main (bae9db2c9) + OTel 1.45.1 | 두 번 모두 유실 |
| 수정 PR #2503 (9fbbac04b) + OTel 1.45.1 | `DiskRetryer`로 넘어가 22~26초에 도착 |

1.45.1이 `requests`를 다시 설치해 주면서 logfire 5.1.1의 import 문제는 사라졌습니다. 그래서 상한을 올리려 하기 쉬운 시점이라, 결과를 [이슈에 공유](https://github.com/pydantic/logfire/issues/2497#issuecomment-6029190023)했습니다. 다른 기여자의 #2503이 실제로 문제를 고친다는 것도 함께 확인했습니다.

## 배포 확인: Logfire 5.2.0 (2026-10-14)

5.2.0 릴리스 노트에 "Fix OTLP byte POST retries through Session.request (#2503)"와 "Support OpenTelemetry 1.45 (#2536)"가 함께 실렸습니다. 재시도를 고친 뒤에 상한을 `<1.46`으로 올린 것입니다.

5.2.0을 기본 설치(OTel 1.45.1)로 받아 같은 실험을 두 번 돌렸습니다. 두 번 모두 `DiskRetryer`로 넘어가 18.8초, 24.6초에 도착했습니다. otel-canary 대시보드의 Logfire 네 칸도 모두 PASS가 됐고, 이제 Phoenix 0.17.2와 같은 환경에 설치됩니다.

## 제안한 방향

POST 요청의 재시도를 `request()`에서 처리하면 두 버전을 모두 덮을 수 있습니다. `requests.Session.post()`도 안에서 `request()`를 거치기 때문입니다.

## 왜 PR이 아니라 이슈였나

- **지금 사용자에게는 영향이 없습니다.** `<1.45` 상한이 있어서, 급한 버그가 아니라 "상한을 올릴 때 알아야 할 것"입니다. 그래서 제목과 첫 줄을 heads-up으로 썼습니다.
- **고치는 방법은 Logfire의 설계 판단입니다.** 재시도, 디스크 재시도, 타임아웃 분할이 얽혀 있어서, 어디서 어떻게 재시도할지는 메인테이너가 정하는 게 맞다고 봤습니다.
- **Logfire는 상한을 한 칸씩 올려 왔습니다.** 1.45 지원 작업을 할 때 이 이슈가 바로 참고되도록, 재현 스크립트와 원인 코드 위치를 모두 담았습니다.

## otel-canary에 남긴 것

- 가짜 수신기에 **장애 주입**(`fail_for_seconds`)을 넣었습니다. HTTP는 503, gRPC는 `UNAVAILABLE`을 돌려줍니다.
- 매일 매트릭스에 장애 주입 셀을 넣는 작업은 [#8](https://github.com/RosieOh/otel-canary/issues/8)입니다. 재시도를 보장하는 SDK에만 켤 계획입니다. OTel 기본 exporter의 재시도(약 8초)로는 15초 장애를 못 넘기는 게 정상이라, 모든 SDK에 켜면 가짜 경보가 납니다.
- **대시보드를 읽을 때 주의할 점**: 예상대로 Logfire의 force 열이 PASS로 바뀌었습니다. 다만 Logfire 릴리스가 아니라 OTel 1.45.1이 `requests`를 되돌린 덕분이었습니다(2026-10-07). 이 이슈가 고쳐지기 전까지 그 PASS는 "상한을 풀어도 된다"는 뜻이 아닙니다. 장애 주입 셀([#8](https://github.com/RosieOh/otel-canary/issues/8))이 생겨야 대시보드만으로 그 판단을 할 수 있습니다.

## 배운 점

- **정상 경로 스모크는 실패 경로의 회귀를 잡지 못합니다.** 첫 요청이 성공하면 재시도 코드는 한 줄도 실행되지 않습니다.
- **라이브러리를 감싼 코드는 조용히 우회될 수 있습니다.** Logfire는 `requests.Session`의 `post()`를 덮어썼는데, OTel이 `request()`를 부르도록 바뀌자 예외 없이 그 코드를 건너뛰었습니다.
- **결론을 내기 전에 그 결론이 틀릴 조건을 찾습니다.** "상한을 풀어도 된다"는 주장은 정상 경로만으로는 증명되지 않았습니다.
- **이슈 하나에 판단에 필요한 것을 모두 담습니다.** 재현 스크립트, 버전, 결과, 원인 코드 위치, 제안을 함께 적으면 메인테이너가 다시 조사하지 않아도 됩니다.

## 스스로 설명해보기

<details>
<summary><b>정상 경로 스모크는 왜 통과했나요?</b></summary>

수신기가 첫 요청에 200을 돌려주면 재시도할 일이 없습니다. `post()`로 보내든 `request()`로 보내든 결과가 같아서, 재시도 코드가 우회된다는 사실이 드러나지 않았습니다.

</details>

<details>
<summary><b>1.44에서는 장애를 어떻게 넘겼나요?</b></summary>

exporter가 `session.post()`를 부르면 Logfire의 `OTLPExporterHttpSession.post()`가 실행됩니다. 실패하면 1초 뒤 한 번 더 시도하고, 그래도 실패하면 배치를 `DiskRetryer`에 넘깁니다. `DiskRetryer`가 디스크에 저장해 두었다가 장애가 끝난 뒤 다시 보내서, 20~26초에 도착했습니다.

</details>

<details>
<summary><b>1.45에서는 왜 span이 사라졌나요?</b></summary>

1.45의 exporter는 `_OTLPHTTPClient`와 `RequestsHTTPTransport`를 거쳐 `session.request()`를 부릅니다. Logfire의 `request()`는 타임아웃만 나눠 적용하고 재시도하지 않습니다. OTel exporter 자체의 재시도는 약 8초 안에 포기하고, `DiskRetryer`에는 한 번도 도달하지 않아 span이 유실됐습니다.

</details>

<details>
<summary><b>예외가 나지 않았는데 유실을 어떻게 확인했나요?</b></summary>

수신기가 요청마다 도착 시각을 기록하게 하고, 75초까지 span이 도착하는지 기다렸습니다. 1.44는 20~26초에 도착했고 1.45는 끝까지 오지 않았습니다. 로그도 달랐습니다. 1.44는 `Currently retrying 1 failed export(s)`, 1.45는 `Failed to export spans batch due to timeout, max retries or shutdown`이 찍혔습니다.

</details>

<details>
<summary><b>어떻게 고치면 되나요?</b></summary>

POST 요청의 재시도를 `request()`에서 처리하면 됩니다. `requests.Session.post()`도 안에서 `request()`를 부르기 때문에, 1.44처럼 `post()`로 오든 1.45처럼 `request()`로 오든 같은 재시도를 거칩니다. 다만 구체적인 설계는 메인테이너가 정할 부분이라 이슈에서는 방향만 제안했습니다.

</details>

<details>
<summary><b>왜 PR이 아니라 이슈로 올렸나요?</b></summary>

지금은 상한 때문에 사용자 영향이 없고, 고치는 방법이 Logfire 내부 설계에 달려 있기 때문입니다. 대신 Logfire가 1.45를 지원하려고 상한을 올릴 때 바로 참고할 수 있게, 재현 스크립트와 원인 코드 위치를 모두 담은 heads-up으로 썼습니다.

</details>

<details>
<summary><b>이 일이 otel-canary를 어떻게 바꿨나요?</b></summary>

force 열의 PASS를 "상한을 풀어도 된다"로 읽으면 안 된다는 걸 알게 됐습니다. 그래서 수신기에 장애 주입을 넣었고, 재시도를 보장하는 SDK에 장애 주입 셀을 추가하는 작업(#8)을 계획했습니다.

</details>

---

[← OpenLLMetry #4526·#4527](OpenLLMetry-4526) · [기여처 분석 스크립트 →](기여처-분석-스크립트)
