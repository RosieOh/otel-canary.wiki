# OpenLLMetry #4526·#4527: 선언하지 않은 의존성

import하는 패키지를 의존성으로 적지 않아도, 다른 패키지가 대신 설치해 주는 동안에는 아무도 모릅니다. 그 "다른 패키지"가 바뀌자 드러난 사례입니다.

**이슈 해결 (다른 기여자의 PR로 머지)** · Python · PR은 닫음

[이슈 #4526](https://github.com/traceloop/openllmetry/issues/4526) · [PR #4527](https://github.com/traceloop/openllmetry/pull/4527) · 머지된 수정 [#4543](https://github.com/traceloop/openllmetry/pull/4543) · 비슷한 사례 [appsignal-python #291](https://github.com/appsignal/appsignal-python/issues/291)

## 한 줄 요약

| | |
|---|---|
| **문제** | traceloop-sdk 0.62.3을 깨끗한 환경에 설치하면 `from traceloop.sdk import Traceloop`부터 `ModuleNotFoundError`로 실패했습니다. |
| **원인** | SDK가 `requests`와 `httpx`를 import하면서 둘 다 의존성으로 선언하지 않았습니다. OTel 1.44까지는 OTel exporter가 `requests`를 대신 설치해 줘서 가려져 있었습니다. |
| **해결** | 두 패키지를 의존성에 추가하는 두 줄짜리 PR을 올렸습니다. |
| **결과** | 3일 뒤 다른 기여자가 같은 변경에 패키징 테스트를 더한 #4543을 올렸고, 메인테이너가 그쪽을 머지해 이슈가 닫혔습니다 (2026-10-05). #4527은 닫았습니다. |

## 먼저 알아둘 개념

| 용어 | 설명 |
|---|---|
| **OpenLLMetry / traceloop-sdk** | Traceloop이 만든 LLM 관측성 SDK입니다. OpenAI, Anthropic 같은 LLM 호출을 OTel span으로 기록합니다. `Traceloop.init()` 한 줄로 설정하고, `@workflow` 같은 데코레이터로 함수를 추적합니다. |
| **선언한 의존성** | `pyproject.toml`의 `dependencies`에 적은 패키지입니다. `pip install traceloop-sdk`를 하면 이것들이 함께 설치됩니다. |
| **전이 의존성** | 내가 선언한 패키지가 다시 선언한 패키지입니다. 내 코드가 이걸 직접 import하면, 중간 패키지가 의존성을 바꾸는 순간 내 코드가 깨집니다. |
| **깨끗한 환경** | 아무것도 설치되지 않은 새 가상환경입니다. 개발자의 환경에는 이것저것 깔려 있어서 선언 누락이 잘 안 보입니다. |

## 어떻게 찾았나

otel-canary의 어댑터를 만들기 전에, SDK마다 새 가상환경에 설치하고 로컬 가짜 수신기로 span을 보내 봤습니다. traceloop-sdk만 span을 보내기도 전에, import에서 죽었습니다.

```text
  File ".../traceloop/sdk/__init__.py", line 17, in <module>
  File ".../traceloop/sdk/images/image_uploader.py", line 5, in <module>
    import requests
ModuleNotFoundError: No module named 'requests'
```

### 첫 진단은 틀렸다

처음엔 "OTel 1.45 때문"이라고 판단했습니다. 1.45에서 HTTP exporter의 전송 계층이 `requests`에서 urllib3로 바뀌었으니까요. 그런데 확인하려고 OTel을 **1.44로 고정해서 다시 돌리자** 이번엔 다른 곳에서 죽었습니다.

```text
  File ".../traceloop/sdk/__init__.py", line 34, in <module>
    from traceloop.sdk.client.client import Client
  ...
  File ".../traceloop/sdk/evaluator/evaluator.py", line 1, in <module>
    import httpx
ModuleNotFoundError: No module named 'httpx'
```

원인은 OTel 버전이 아니라 **선언 누락**이었습니다. OTel 1.45는 가려주던 것을 멈췄을 뿐입니다. 버전 하나만 보고 원인을 단정했다면, 이슈에 틀린 원인을 적었을 겁니다.

## 원인

실선은 선언한 의존성, 점선은 선언 없이 import만 하는 관계입니다.

**OTel 1.44까지**: `requests`는 exporter 덕분에 설치되고, `httpx`만 빠집니다.

```mermaid
flowchart LR
    T1["traceloop-sdk"] -->|"선언"| E1["exporter-otlp-proto-http 1.44"]
    E1 -->|"선언"| R1["requests"]
    T1 -.->|"import만 함"| R1
    T1 -.->|"import만 함"| H1["httpx<br/>설치 안 됨"]
    style H1 stroke:#b91c1c,stroke-width:2px
```

**OTel 1.45부터**: exporter가 urllib3로 옮겨 가면서 `requests`도 빠집니다.

```mermaid
flowchart LR
    T2["traceloop-sdk"] -->|"선언"| E2["exporter-otlp-proto-http 1.45"]
    E2 -->|"선언"| U2["http-transport와 urllib3"]
    T2 -.->|"import만 함"| R2["requests<br/>설치 안 됨"]
    T2 -.->|"import만 함"| H2["httpx<br/>설치 안 됨"]
    style R2 stroke:#b91c1c,stroke-width:2px
    style H2 stroke:#b91c1c,stroke-width:2px
```

- **`requests`**: OTel 1.44까지는 HTTP exporter가 `requests`를 의존성으로 가지고 있어서 함께 설치됐습니다. 1.45에서 전송 계층이 urllib3로 바뀌며([opentelemetry-python#5389](https://github.com/open-telemetry/opentelemetry-python/pull/5389)) `requests`는 선택 사항이 됐습니다.
- **`httpx`**: 원래부터 아무도 설치해 주지 않았습니다. OpenAI SDK처럼 `httpx`를 설치하는 패키지와 함께 쓰는 경우가 많아서 가려져 있었던 것으로 보입니다.

0.62.3에서 두 패키지를 import하는 모듈:

| 패키지 | 모듈 |
|---|---|
| `requests` | `sdk/client/http.py`, `sdk/datasets/attachment.py`, `sdk/fetcher.py`, `sdk/images/image_uploader.py` |
| `httpx` | `sdk/client/client.py`, `sdk/evaluator/evaluator.py`, `sdk/evaluator/stream_client.py`, `sdk/experiment/experiment.py`, `sdk/guardrail/guardrail.py` |

모두 `traceloop.sdk`를 import하는 순간 함께 불러와져서, SDK를 쓰는 모든 사람이 영향을 받습니다.

## 이슈 #4526

저장소의 버그 리포트 템플릿을 그대로 따랐습니다.

- **재현 단계**: 새 venv → `pip install traceloop-sdk==0.62.3` → import. OTel 1.44로 고정했을 때 `httpx`에서 실패하는 것도 함께 적었습니다.
- **기대 동작**: `pip install traceloop-sdk`만으로 import가 되어야 한다.
- **추가 맥락**: 두 패키지를 import하는 모듈 목록, `main`의 `pyproject.toml`에도 없다는 확인, 같은 유형의 다른 사례(appsignal-python #291).
- **"Are you willing to submit PR?"**: 예. 그리고 이슈를 올린 뒤 바로 PR을 이어서 올렸습니다.

## PR #4527

```diff
 # packages/traceloop-sdk/pyproject.toml
 dependencies = [
   ...
   "deprecated>=1.2.14,<2",
   "aiohttp>=3.11.11,<4",
   "cuid>=0.4,<0.5",
+  "httpx>=0.23.0,<1",
+  "requests>=2.31.0,<3",
 ]
```

### 버전 범위를 이렇게 정한 이유

| 패키지 | 범위 | 근거 |
|---|---|---|
| `httpx` | `>=0.23.0,<1` | SDK가 쓰는 것은 `AsyncClient`, `Timeout`, `Response`, `TimeoutException`, `ConnectError`뿐이고, 이 범위에서 안정적입니다. OpenAI SDK가 허용하는 범위와 같아서 둘을 함께 설치할 수 있습니다. |
| `requests` | `>=2.31.0,<3` | 저장소에 이미 있는 `types-requests>=2.31.0,<3` 고정과 맞췄습니다. |

범위를 너무 좁히면 사용자의 다른 패키지와 충돌하고, 너무 넓히면 SDK가 쓰는 API가 없는 버전이 설치될 수 있습니다. 실제로 쓰는 API와 가장 흔히 함께 설치되는 패키지(OpenAI SDK)를 기준으로 삼았습니다.

### lock 파일이 크게 바뀐 이유

패키지의 lock 타깃(`uv lock`)을 돌리자 `uv.lock`이 +40/−36줄 바뀌었습니다. 두 의존성 추가 외에, 지난 릴리스 뒤로 lock에 반영되지 않았던 로컬 경로 패키지의 버전(0.62.1 → 0.62.3)과 의존성 마커 하나가 함께 갱신됐습니다. 리뷰어가 "왜 상관없는 줄이 바뀌었지?" 하지 않도록 PR 본문에 따로 설명했습니다.

### 검증

- wheel을 빌드해서 새 가상환경에 설치했습니다. 저장소 안에서 editable로 설치하면 다른 개발 의존성이 가려줄 수 있기 때문입니다.
- OTel 1.45.0과 1.44.0 모두에서 `from traceloop.sdk import Traceloop`가 됩니다.
- `Traceloop.init()`과 `@workflow` span이 로컬 OTLP 수신기에 HTTP와 gRPC 모두로 도착합니다.

### 커밋 메시지

```text
fix(sdk): declare requests and httpx as dependencies

traceloop.sdk imports both at import time, but neither was declared, so a
clean install failed with ModuleNotFoundError: on requests with
OpenTelemetry 1.45, whose HTTP exporter no longer depends on it, and on
httpx with 1.44.

uv lock also refreshes the local path packages to 0.62.3.

Fixes #4526
```

## 결과: 다른 PR로 머지됐다

| 때 | 일 |
|---|---|
| 2026-09-29 | 이슈 #4526과 PR #4527을 올림. CLA 서명, CodeRabbit·GitGuardian 통과. 첫 기여자라 CI는 메인테이너 승인 대기 |
| 2026-09-29 | 0.62.4가 수정 없이 릴리스됨 |
| 2026-09-30 | 이슈에 [0.62.4에서도 재현된다는 결과](https://github.com/traceloop/openllmetry/issues/4526#issuecomment-5903472437)를 덧붙이고, PR 브랜치에 main을 합침 |
| 2026-10-02 | 다른 기여자(SwatiPoojary)가 같은 변경에 패키징 테스트를 더한 [#4543](https://github.com/traceloop/openllmetry/pull/4543)을 올림 |
| 2026-10-04 | 메인테이너(doronkopit5)가 #4543에 "httpx 범위를 `>=0.23.0,<1`로 낮춰 달라"고 리뷰. #4527에 있던 범위와 같음 |
| 2026-10-05 | #4543 머지, 이슈 #4526 닫힘 |
| 2026-10-06 | "같은 변경이 #4543으로 들어갔다"는 댓글과 함께 #4527을 닫음 |

#4527은 리뷰를 받지 못했지만, 보고한 원인과 고치는 방법(두 패키지 선언, 같은 버전 범위)은 그대로 main에 들어갔습니다. #4543도 본문 첫 줄이 "Fixes #4526"입니다.

이 저장소는 외부 PR이 잘 머지되지 않는 곳입니다. 기여처를 고를 때 측정한 코호트에서 외부인 PR 59개 중 머지된 것은 없었고, 81%가 열려 있었습니다 ([기여 노트](기여-노트)). 그래도 PR까지 올린 이유는 이렇습니다.

- 이슈만으로도 같은 오류를 만난 사용자가 원인과 우회 방법(`requests`, `httpx`를 직접 설치)을 찾을 수 있습니다.
- 수정이 두 줄이라 리뷰 부담이 작습니다. 메인테이너가 직접 고치더라도 그대로 가져다 쓸 수 있습니다.

otel-canary 대시보드에서는 traceloop의 8셀이 아직 모두 FAIL입니다. 수정이 담긴 릴리스가 나오면 다음 날부터 PASS로 바뀌어야 합니다. 바뀌지 않는다면 그것도 새로운 발견입니다.

## 배운 점

- **대조군을 돌립니다.** "새 버전에서 깨졌다"를 확인하려면 이전 버전에서도 돌려 봐야 합니다. 이번엔 이전 버전에서 다른 이유로 깨지는 것을 보고 원인을 바로잡았습니다.
- **선언 누락은 다른 패키지가 가려줍니다.** 개발 환경이나 함께 쓰는 패키지가 대신 설치해 주는 동안에는 드러나지 않습니다. 깨끗한 환경에서 wheel로 설치해 봐야 합니다.
- **작은 PR일수록 근거를 적습니다.** 두 줄짜리 변경이라도 버전 범위의 근거와 lock 파일 변경 이유를 적어 두면 리뷰가 빨라집니다.
- **첫 PR은 메인테이너 눈에 띄기 어렵습니다.** CI 승인조차 받지 못한 PR은 목록에서 묻히기 쉽고, 그사이 다른 사람의 PR이 먼저 리뷰될 수 있습니다. 머지가 드문 저장소에서는 이슈 보고 자체를 주된 기여로 보고, 중복 PR이 머지되면 깔끔하게 닫는 것까지가 마무리입니다.
- **같은 유형은 또 나옵니다.** traceloop, Logfire 5.1.1, appsignal이 모두 `requests`를 OTel을 통해 간접적으로 얻고 있었습니다. 그래서 otel-canary에 선언되지 않은 의존성 검사([#9](https://github.com/RosieOh/otel-canary/issues/9))를 계획했습니다.

## 스스로 설명해보기

<details>
<summary><b>이게 OTel 1.45의 버그가 아닌 이유는요?</b></summary>

OTel 1.45는 HTTP exporter의 전송 계층을 urllib3로 바꾸면서 `requests`를 필수 의존성에서 뺐을 뿐입니다. traceloop-sdk가 `requests`를 쓰려면 스스로 선언해야 했습니다. OTel을 1.44로 고정해도 `httpx`에서 실패한다는 점이 원인이 OTel이 아니라 선언 누락이라는 증거입니다.

</details>

<details>
<summary><b>왜 이렇게 오래 드러나지 않았을까요?</b></summary>

`requests`는 OTel 1.44까지 HTTP exporter가 대신 설치해 줬고, `httpx`는 OpenAI SDK 같은 LLM 클라이언트가 설치해 줬습니다. traceloop-sdk는 보통 LLM 클라이언트와 함께 쓰이니, SDK만 따로 깨끗한 환경에 설치해 import하는 경우가 드물었을 것입니다.

</details>

<details>
<summary><b>httpx의 버전 범위는 어떻게 정했나요?</b></summary>

SDK가 실제로 쓰는 API(`AsyncClient`, `Timeout`, `Response`, `TimeoutException`, `ConnectError`)가 0.23부터 1 미만까지 안정적인 것을 확인했습니다. 그리고 OpenAI SDK가 허용하는 범위와 같게 맞춰서, 가장 흔한 조합에서 충돌이 나지 않게 했습니다.

</details>

<details>
<summary><b>검증을 왜 wheel로 했나요?</b></summary>

저장소 안에서 개발용으로 설치하면 테스트·개발 의존성이 `requests`나 `httpx`를 이미 설치해 둘 수 있습니다. 그러면 선언이 빠져 있어도 통과합니다. 사용자와 같은 조건을 만들려면 wheel을 빌드해 아무것도 없는 가상환경에 설치해야 합니다.

</details>

<details>
<summary><b>머지가 잘 안 되는 저장소라는 걸 알면서 왜 PR을 냈나요?</b></summary>

이슈만으로도 사용자에게 원인과 우회 방법이 전달되고, PR은 두 줄이라 메인테이너가 부담 없이 가져갈 수 있습니다. 머지 여부와 상관없이 문제를 정확히 기록하는 것 자체가 기여라고 봤고, 기대치는 측정한 숫자로 미리 조정해 두었습니다.

</details>

---

[← kgateway #14769](kgateway-14769) · [Logfire #2497 →](Logfire-2497)
