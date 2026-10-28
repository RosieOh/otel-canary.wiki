# otel-canary

LLM 관측성 SDK가 OpenTelemetry Python의 **새 버전과 아직 릴리스되지 않은 main**에서도 동작하는지 매일 확인하는 호환성 카나리입니다.

- **대시보드**: https://rosieoh.github.io/otel-canary/ (매일 오전 중 갱신)
- **저장소**: https://github.com/RosieOh/otel-canary

## 왜 만들었나

2026년 9월 25일 OpenTelemetry Python 1.45.0이 나오자 LLM 관측성 SDK들이 한꺼번에 흔들렸습니다.

- Arize Phoenix는 `register()` 한 줄에서 앱이 죽었습니다.
- arize-otel과 rhesis도 같은 원인으로 깨졌습니다.
- W&B Weave는 급히 버전 상한을 걸었습니다.

원인이 된 변경([open-telemetry/opentelemetry-python#5389](https://github.com/open-telemetry/opentelemetry-python/pull/5389))은 릴리스 6주 전인 8월 12일부터 main에 있었습니다. main으로 매일 테스트하는 곳이 있었다면 사용자보다 먼저 알 수 있었습니다. Rust에는 이런 생태계 회귀 검사 도구([crater](https://github.com/rust-lang/crater))가 있지만, Python·OpenTelemetry 쪽에서는 찾지 못했습니다.

## 매일 확인하는 것

SDK 5개를 전송 방식별로, 네 가지 설치 조건에서 확인합니다. 모두 28셀입니다.

| 열 | 뜻 |
|---|---|
| previous release | 직전 OTel 릴리스. SDK가 허용하는 대로 설치 |
| latest release | 최신 OTel 릴리스. SDK가 허용하는 대로 설치 |
| latest, SDK bounds ignored | SDK의 버전 상한을 무시하고 최신 릴리스를 강제. 상한이 여전히 필요한지 봄 |
| main (unreleased) | OTel core·contrib main을 그날의 커밋으로 설치. 다음 릴리스에서 깨질 곳을 미리 봄 |

| SDK | 전송 방식 |
|---|---|
| arize-phoenix-otel | HTTP, gRPC |
| langfuse | HTTP |
| traceloop-sdk | HTTP, gRPC |
| logfire | HTTP |
| weave | HTTP |

## 위키 둘러보기

**otel-canary**

- [동작 방식](동작-방식): 셀 하나가 설치되고, span을 보내고, 판정되는 과정
- [매일 실행과 경보](매일-실행과-경보): 매트릭스, 대시보드, 경보 이슈
- [로컬에서 실행하기](로컬에서-실행하기)
- [SDK 어댑터](SDK-어댑터)
- [설계 결정과 교훈](설계-결정과-교훈): 가짜 실패를 가려내는 장치와 뒤집힌 판단들

**기여 노트**

- [기여 노트](기여-노트): 전체 현황과 기여할 곳을 고른 방법
- [Phoenix #16549](Phoenix-16549): OTel 1.45에서 `register()`가 죽던 버그 수정 (머지, 0.17.2 배포)
- [kgateway #14769](kgateway-14769): OIDC 연결 실패 메시지에 URL 표시 (머지, v2.5.0-rc.1)
- [OpenLLMetry #4526·#4527](OpenLLMetry-4526): traceloop-sdk의 선언되지 않은 의존성
- [Logfire #2497](Logfire-2497): OTel 1.45가 재시도를 우회하는 문제 (5.2.0에서 수정)
- [기여처 분석 스크립트](기여처-분석-스크립트)

> OpenTelemetry 프로젝트나 CNCF와 관계없는 개인 프로젝트입니다.
