# kgateway #14769: OIDC 연결 실패 메시지에 "어느 URL인지" 알려주기

오류 메시지 한 줄을 고친 작은 변경이지만, 운영자가 장애 원인을 찾는 시간과 비밀 정보 노출을 함께 다룬 사례입니다.

**머지됨** (2026-10-15) · v2.5.0-rc.1 · Go · DCO · kind/fix

[이슈 #14750](https://github.com/kgateway-dev/kgateway/issues/14750) · [PR #14769](https://github.com/kgateway-dev/kgateway/pull/14769) · [선점 코멘트](https://github.com/kgateway-dev/kgateway/issues/14750#issuecomment-5882110580)

## 한 줄 요약

| | |
|---|---|
| **문제** | 로그인 공급자(IdP)의 설정을 가져오지 못하면 TrafficPolicy 상태에 `unexpected status code 503`만 떠서, 공급자가 여러 개일 때 어느 쪽이 죽었는지 알 수 없었습니다. |
| **해결** | 오류 메시지에 discovery URL을 넣되, URL 안의 비밀번호는 `url.Redacted()`로 가렸습니다. 기존 로그의 `issuer_uri` 필드에도 같은 마스킹을 적용했습니다. |
| **결과** | 리뷰어의 제안(어느 GatewayExtension인지도 표시)까지 반영해 2026-10-15에 머지됐습니다. v2.5.0-beta.2와 v2.5.0-rc.1 릴리스 노트에 실렸습니다. |

## 먼저 알아둘 개념

| 용어 | 설명 |
|---|---|
| **kgateway** | Kubernetes용 API·AI 게이트웨이입니다. 사용자가 YAML로 정책을 쓰면 kgateway가 이를 Envoy 프록시 설정으로 번역합니다. 2018년 Solo.io의 Gloo로 시작한 CNCF 샌드박스 프로젝트이고, 스타는 5.7천 개입니다. |
| **OIDC (OpenID Connect)** | "구글로 로그인" 같은 로그인 표준입니다. 로그인을 대신 처리해 주는 곳을 IdP(Identity Provider)라고 부릅니다. Keycloak, Okta, Azure AD가 대표적입니다. |
| **Issuer와 discovery** | IdP 주소(issuer) 뒤에 `/.well-known/openid-configuration`을 붙여 요청하면, 토큰 발급 주소·로그인 주소·공개키 주소가 담긴 JSON을 받을 수 있습니다. 이 과정을 discovery라고 합니다. kgateway는 이 JSON으로 Envoy의 로그인 설정을 만듭니다. |
| **GatewayExtension과 TrafficPolicy** | GatewayExtension에 IdP 정보(`issuerURI` 등)를 적고, TrafficPolicy가 이를 참조해 특정 경로에 로그인을 붙입니다. GatewayExtension 하나를 여러 TrafficPolicy가 함께 참조할 수 있습니다. |
| **Status condition** | 쿠버네티스 리소스의 `status`에 "적용됨/거절됨, 그 이유"를 적는 칸입니다. 문제가 생기면 운영자가 `kubectl describe`로 가장 먼저 보는 곳입니다. |
| **캐시와 재시도** | kgateway는 discovery 결과를 성공이든 실패든 캐시하고, 백그라운드에서 다시 시도합니다. 실패하면 30초부터 간격을 두 배씩 늘려 최대 5분까지 재시도합니다. 한 번 성공한 설정은 이후에 실패해도 계속 씁니다. |

```mermaid
flowchart LR
    TA["TrafficPolicy A<br/>로그인이 필요한 경로"] -->|"참조"| GE["GatewayExtension<br/>issuerURI"]
    TB["TrafficPolicy B<br/>로그인이 필요한 경로"] -->|"참조"| GE
    GE --> KG["kgateway<br/>discovery와 캐시"]
    KG -->|"GET .well-known/openid-configuration"| IDP["IdP<br/>Keycloak, Okta 등"]
    KG -.->|"실패하면"| ST["A와 B의 status에<br/>캐시된 오류 메시지"]
    style ST stroke:#b91c1c,stroke-width:2px
```

discovery가 실패하면 오류가 GatewayExtension에 캐시되고, 이를 참조하는 모든 TrafficPolicy가 "거절됨" 상태가 되면서 그 오류 메시지가 `status`에 찍힙니다.

## 무슨 문제였나

discovery가 실패하면 TrafficPolicy의 `status`에는 이런 메시지만 남았습니다.

```text
error discovering OpenID provider config; unexpected status code 503
```

GatewayExtension이 하나뿐이면 괜찮습니다. 하지만 사내 Keycloak, Azure AD B2C, Okta처럼 IdP가 여러 개인 클러스터에서 하나가 503을 내면, `status`만 봐서는 어느 IdP가 죽었는지 알 수 없습니다. 결국 컨트롤러 로그를 뒤져 `issuer_uri` 필드를 찾아야 했습니다.

> **숨어 있던 두 번째 문제**: 그 로그의 `issuer_uri`는 사용자가 쓴 주소를 그대로 찍고 있었습니다. 주소에 `https://client:secret@idp.example.com`처럼 비밀번호가 들어 있으면, 그 비밀번호가 로그 수집 시스템까지 그대로 퍼집니다.

## 이슈가 요구한 것

이슈 #14750은 쓰기 권한이 있는 COLLABORATOR(DuncanDoyle)가 올렸습니다. 고칠 위치를 줄 번호까지 짚고, 수정 방법과 완료 기준을 적어 둔 좋은 이슈였습니다.

1. **상태에 URL 표시**: 200이 아닌 응답과 해석할 수 없는 응답 본문, 두 가지 실패 모두 TrafficPolicy 상태에 discovery URL이 나와야 합니다.
2. **비밀번호는 모든 곳에서 가림**: issuer URI 속 비밀번호는 로그와 상태 어디에서도 드러나면 안 됩니다. 기존 `issuer_uri` 로그 필드도 포함입니다.
3. **통신 오류엔 URL 한 번만**: 통신 자체가 실패한 오류에는 Go가 이미 URL을 넣어 주니, 거기에 또 덧붙이지 말아야 합니다.

이슈에는 열린 질문이 하나 있었습니다. **쿼리 문자열도 지울 것인가.** 쿼리에는 진단에 쓸모 있는 정보가 들어 있을 수 있어서, 명시적으로 정하자고 했습니다.

## 해결: 바꾼 코드

### ① URL을 가리는 헬퍼

```go
// pkg/kgateway/extensions2/plugins/trafficpolicy/oidc.go

// redactURL masks the password in rawURL's userinfo so the URL can be logged and surfaced in
// status. The query string is kept, since parameters such as Azure AD B2C's ?p=<policy> help
// tell which provider configuration failed.
func redactURL(rawURL string) string {
	u, err := url.Parse(rawURL)
	if err != nil {
		return "<invalid URL>"
	}
	return u.Redacted()
}
```

Go 표준 라이브러리의 `url.URL.Redacted()`는 비밀번호만 `xxxxx`로 바꾸고, 사용자 이름과 쿼리는 그대로 둡니다. 주소를 해석할 수 없을 때는 원문을 찍지 않고 `<invalid URL>`을 돌려줍니다.

### ② 오류 세 곳에 URL 넣기

URL 마스킹은 요청마다 할 필요가 없어서, 함수 시작에서 한 번만 계산합니다.

```diff
 func (o *oidcProviderConfigDiscoverer) discover(ctx context.Context, discoveryURL string) (*oidcProviderConfig, error) {
+	redactedURL := redactURL(discoveryURL)
 	...
 	// 500·502·503·504: 재시도하는 실패
-	return fmt.Errorf("error discovering OpenID provider config; unexpected status code %d", resp.StatusCode)
+	return fmt.Errorf("error discovering OpenID provider config at %s; unexpected status code %d", redactedURL, resp.StatusCode)

 	// 200인데 JSON을 해석하지 못함
-	return retry.Unrecoverable(fmt.Errorf("error decoding OpenID provider config: %w", err))
+	return retry.Unrecoverable(fmt.Errorf("error decoding OpenID provider config at %s: %w", redactedURL, err))

 	// 그 밖의 상태 코드: 재시도하지 않는 실패
-	return retry.Unrecoverable(fmt.Errorf("error discovering OpenID provider config; unexpected status code %d", resp.StatusCode))
+	return retry.Unrecoverable(fmt.Errorf("error discovering OpenID provider config at %s; unexpected status code %d", redactedURL, resp.StatusCode))
```

### ③ 로그 두 곳 마스킹

```diff
-	logger.Warn("error refreshing OpenID provider config", "issuer_uri", issuerURI, ...)
+	logger.Warn("error refreshing OpenID provider config", "issuer_uri", redactURL(issuerURI), ...)
```

### ④ 일부러 건드리지 않은 곳

통신 자체가 실패할 때(`client.Do` 오류)는 Go의 HTTP 클라이언트가 이미 URL을 넣고 비밀번호도 `***`로 가려줍니다. 여기에 URL을 또 붙이면 한 메시지에 URL이 두 번 나와서, 이슈의 세 번째 기준에 어긋납니다.

### 결과 비교

| | 메시지 |
|---|---|
| **Before** · 어느 IdP인지 모름 | `error discovering OpenID provider config; unexpected status code 503` |
| **After** · URL로 바로 식별 | `error discovering OpenID provider config at https://idp.example.com/.well-known/openid-configuration; unexpected status code 503` |

### 비밀번호가 가려지는 방식

| 어디서 | 누가 가리나 | 결과 예시 |
|---|---|---|
| 상태 코드·디코딩 오류 (이번 수정) | `url.URL.Redacted()` | `http://client:xxxxx@idp.example.com/.well-known/openid-configuration` |
| 통신 실패 오류 (원래 동작) | Go `net/http` 클라이언트 | `http://client:***@idp.example.com/.well-known/openid-configuration` |
| `issuer_uri` 로그 (이번 수정) | `redactURL` | `http://client:xxxxx@idp.example.com` |

> **쿼리 문자열은 남겼다**: Azure AD B2C는 `?p=<policy>`처럼 쿼리로 어떤 로그인 정책인지 구분합니다. 쿼리를 지우면 같은 IdP 안에서 어느 정책이 실패했는지 알 수 없습니다. 그래서 비밀번호만 가리고 쿼리는 남기자고 선점 코멘트에서 먼저 제안했습니다. 메인테이너가 지우자고 하면 `u.RawQuery = ""` 한 줄만 추가하면 됩니다.

> **오류 메시지를 바꿔도 부작용이 없는 이유**: kgateway는 이전 결과와 새 결과의 오류 문자열이 같은지 비교해서(`sameOutcome`), 다를 때만 설정을 다시 계산합니다. URL은 issuer마다 고정이라, 같은 실패가 반복되면 문자열도 똑같습니다. 그래서 불필요한 재계산이 생기지 않습니다.

## 테스트

이 파일의 기존 테스트는 testify의 `require`를 쓰고 있어서 같은 스타일을 따랐습니다. 테스트 서버는 Go의 `httptest`로 띄웁니다.

| 테스트 | 확인하는 것 |
|---|---|
| `TestOIDCConfigDiscovery` (기존 표에 한 줄 추가) | 404, 500, 잘못된 JSON 등 모든 오류 케이스가 discovery URL을 포함하는지 |
| `TestOIDCConfigDiscoveryErrorMasksCredentials` (새로 추가) | issuer에 `client:s3cret@`을 넣었을 때, 404 응답과 통신 실패 모두 URL은 보이고 `s3cret`은 안 보이는지 |
| `TestRedactURL` (새로 추가) | 비밀번호 없음, 비밀번호 가림, 쿼리 유지, 해석할 수 없는 URL의 네 가지 경우 |

```go
// TestOIDCConfigDiscoveryErrorMasksCredentials (요약, 한글 주석은 설명용)
tests := []struct {
	name          string
	closeServer   bool   // true면 서버를 닫아 통신 실패를 만든다
	errorContains string
}{
	{name: "unexpected status code", errorContains: "client:xxxxx@"},  // url.Redacted()
	{name: "transport failure", closeServer: true, errorContains: "client:***@"},  // net/http
}
...
issuerURL.User = url.UserPassword("client", "s3cret")
_, err = o.get(context.Background(), issuer)

r.Contains(err.Error(), tt.errorContains+issuerURL.Host+wellKnownOpenIDConfPath)
r.NotContains(err.Error(), "s3cret", "the password should be masked")
```

통신 실패는 테스트 서버를 띄웠다가 곧바로 닫아서 만듭니다. 연결이 거부되면 재시도가 5번 일어나기 때문에 이 케이스는 1.5초쯤 걸립니다.

## 검증

kgateway의 PR 전 체크리스트(`CLAUDE.md`, `AGENTS.md`)에 적힌 검사를 로컬에서 모두 돌렸습니다.

| 확인 항목 | 결과 |
|---|---|
| 패키지 전체 테스트 · Go 1.26.8 (CI와 같은 버전) | 통과 |
| 패키지 전체 테스트 · Go 1.27.1 (로컬) | 통과 |
| `go vet` | 통과 |
| `make fmt-go-changed` (포맷터) | 바뀐 것 없음 |
| `make verify` (생성 코드를 다시 만들고 차이 확인) | 차이 없음 |
| 저장소 전용 golangci-lint (krtequals 분석기 포함) | 이슈 0개 |

검증하면서 알게 된 것:

- 로컬에 Go가 없어서 Homebrew로 1.27.1을 설치했습니다. 저장소는 1.26.8을 요구하는데, Go의 `GOTOOLCHAIN` 기능이 정확한 버전을 자동으로 받아 lint와 테스트에 썼습니다.
- `make analyze`는 저장소 전체를 검사하고 YAML 포맷팅까지 해서, 관련 없는 파일이 바뀔 수 있습니다. 그래서 커스텀 linter 바이너리만 빌드해 수정한 패키지에 같은 설정으로 돌렸습니다.
- `make verify`가 도는 동안에는 생성 파일을 지웠다가 다시 만들어서, `git diff`가 잠시 수천 줄 삭제로 보였습니다. 커밋끼리 비교해 실제 변경이 두 파일(+103/−5)뿐임을 확인했습니다.

## PR을 올리기까지

시간은 모두 한국 시간입니다.

| 때 | 일 |
|---|---|
| 2026-09-24 20:36 | 이슈 #14750이 `kind/fix` 라벨로 올라옵니다. |
| 2026-09-29 10:50 | 이슈에 선점 코멘트를 남깁니다. 이슈가 제안한 방법을 따르겠다고 밝히고, 쿼리 문자열은 남기자는 의견을 붙였습니다. |
| 2026-09-29 11:07 | PR #14769를 제출합니다. DCO와 labeler 검사가 통과하고, `kind/fix`와 `release-note` 라벨이 자동으로 붙습니다. |
| 2026-10-06 11:37 | 일주일 동안 CI 승인이 없어, 이슈를 올린 DuncanDoyle에게 정중히 리마인드합니다. |
| 2026-10-07 01:26 | 메인테이너 andy-fong이 리뷰어로 davidjumani를 지정합니다. |
| 2026-10-09 06:48 | 리뷰어가 직접 main을 브랜치에 합치고 CI를 돌립니다. 검사 30개가 모두 통과합니다. |
| 2026-10-09 06:56 | 리뷰 의견: status가 실패한 GatewayExtension의 이름도 보여주면 좋겠다. |
| 2026-10-12 | 제안을 반영한 커밋(fb419b190)을 올리고 답글을 남깁니다. |
| 2026-10-14 01:12 | 리뷰어가 main을 다시 합치고 CI를 돌립니다. 반영 커밋을 포함해 검사 30개가 모두 통과합니다. |
| 2026-10-15 02:32 | 리뷰어가 승인하고 머지 큐에 넣습니다. |
| 2026-10-15 03:00 | 머지됩니다([9e4d8c55](https://github.com/kgateway-dev/kgateway/commit/9e4d8c5592e3db98982ca84966cc15128ed6d593)). PR을 낸 지 16일, 리뷰 반영 뒤 2일 반 만입니다. 이슈 #14750도 닫힙니다. |
| 2026-10-22, 10-28 | v2.5.0-beta.2와 v2.5.0-rc.1 릴리스 노트에 실립니다. |

### kgateway만의 규칙 세 가지

- **DCO 서명**: 모든 커밋에 `Signed-off-by` 줄이 필요합니다. `git commit -s`로 커밋하면 자동으로 붙습니다. CLA와 달리 따로 서명할 문서는 없습니다.
- **PR 템플릿**: 본문에 Description, Change Type(`/kind fix`), Changelog(`release-note` 코드 블록)가 있어야 합니다. labeler라는 필수 검사가 본문을 읽어 확인합니다.
- **CLI의 함정**: `gh pr create --body-file`로 올리면 GitHub가 템플릿을 채워주지 않습니다. 그래서 템플릿 구조를 본문에 직접 옮겨 적었습니다.

PR 본문의 필수 부분:

````markdown
# Change Type

/kind fix

# Changelog

```release-note
fix: OpenID discovery failures now name the discovery URL, with any password masked,
in the status of TrafficPolicies that reference the GatewayExtension
```
````

## 리뷰 반영: 어느 GatewayExtension인지도 표시

리뷰어의 의견은 이랬습니다.

> It might help to also wrap gatewayExtension.Err with gwExtNN in FetchGatewayExtension so the status names the failing GatewayExtension as well - as mentioned in the issue

URL만으로는 "어느 주소가 실패했는지"는 알 수 있어도 "어느 리소스를 고쳐야 하는지"는 한 번 더 찾아야 합니다. 그래서 오류 앞에 GatewayExtension의 `네임스페이스/이름`을 붙였습니다. 바로 위의 "찾을 수 없음" 오류가 이미 쓰던 형태를 그대로 따랐습니다.

```diff
 // pkg/kgateway/extensions2/plugins/trafficpolicy/constructor.go
 	if gatewayExtension == nil {
 		return nil, fmt.Errorf("%s: %w", gwExtNN.String(), pluginutils.ErrGatewayExtensionNotFound)
 	}
 	if gatewayExtension.Err != nil {
-		return gatewayExtension, gatewayExtension.Err
+		return gatewayExtension, fmt.Errorf("%s: %w", gwExtNN.String(), gatewayExtension.Err)
 	}
```

`%w`로 감쌌기 때문에 `errors.Is`로 원래 오류를 찾는 코드는 그대로 동작합니다.

### 한 줄이지만 영향은 다섯 곳

`FetchGatewayExtension`은 OIDC만 쓰는 함수가 아닙니다. ExtAuth, ExtProc, RateLimit, JWT, OAuth2 정책이 모두 이 함수로 GatewayExtension을 가져옵니다. 그래서 변환기(translator)의 기대 출력 파일 네 개가 함께 바뀌었습니다.

```diff
-          message: 'extauth: failed to resolve ExtAuth gRPC backend: missing reference grant'
+          message: 'extauth: denied/denied-extauth-ext: failed to resolve ExtAuth gRPC backend: missing reference grant'
```

| 확인 항목 | 결과 |
|---|---|
| 새 테스트 `TestFetchGatewayExtensionErrorNamesTheExtension` (실패, 없음, 정상 세 경우) | 통과. 수정을 빼면 실패하는 것도 확인 |
| trafficpolicy 패키지 전체 테스트 · Go 1.26.8 | 통과 |
| translator 테스트 · Go 1.26.8 | 기대 출력 4개를 갱신한 뒤 통과 |
| 저장소 전용 golangci-lint | 이슈 0개 |
| `make verify` | 차이 없음 |

기대 출력은 전체를 다시 만들지 않고, 실패한 네 케이스만 지정해서 갱신했습니다. 전체를 갱신하면 관련 없는 파일이 섞여 들어갈 수 있기 때문입니다. PR 설명과 release note도 바뀐 범위에 맞게 고쳤습니다.

## 남은 이야기

### 재시도하면 URL이 여러 번 나온다

500·502·503·504는 최대 5번까지 재시도합니다. 재시도 라이브러리(retry-go)는 마지막 오류에 시도마다의 메시지를 모두 이어 붙이기 때문에, 5xx가 계속되면 `status`에 URL이 다섯 번 나옵니다. 실제 테스트 로그는 이랬습니다.

```text
All attempts fail:
#1: error discovering OpenID provider config at http://127.0.0.1:65233/.well-known/openid-configuration; unexpected status code 503
#2: error discovering OpenID provider config at http://127.0.0.1:65233/.well-known/openid-configuration; unexpected status code 503
...
#5: error discovering OpenID provider config at http://127.0.0.1:65233/.well-known/openid-configuration; unexpected status code 503
```

`retry.LastErrorOnly(true)`를 쓰면 마지막 오류만 남길 수 있습니다. 하지만 캐시되는 오류 메시지 자체가 바뀌는 별도의 변경이라 이번 PR에서는 빼고, PR 설명의 Additional Notes에 적어 두었습니다.

### 머지 뒤 남은 것

- 쿼리 문자열을 남긴 결정은 리뷰에서 언급 없이 그대로 받아들여졌습니다.
- 릴리스 노트에는 PR 설명의 release-note 블록이 그대로 실렸습니다.

```text
* fix: The status of a TrafficPolicy now names the failing GatewayExtension, and OpenID discovery failures name the discovery URL with any password masked (#14769)
```

## 배운 점

- **좋은 이슈는 방법과 기준을 줍니다.** 그대로 따르되, 열린 질문(쿼리)은 선점 코멘트에서 내 의견을 먼저 밝혔습니다.
- **오류 메시지는 운영자의 첫 단서입니다.** "무엇이 실패했는지"와 함께 "어디서"를 알려줘야 합니다. 단, 비밀 정보는 가립니다.
- **메시지를 바꾸기 전에 그 문자열을 쓰는 곳을 찾습니다.** 이번에는 `sameOutcome`이 오류 문자열을 비교하고 있었습니다.
- **저장소의 규칙은 필수 검사입니다.** DCO, PR 템플릿, labeler를 지키지 않으면 코드와 상관없이 CI에서 떨어집니다.
- **범위를 지킵니다.** 재시도 메시지 중복처럼 발견한 다른 문제는 고치지 않고 설명에 남겼습니다.
- **공용 함수를 고치면 호출하는 곳을 모두 봅니다.** 리뷰에서 요청받은 한 줄이 다섯 종류의 정책에 영향을 줬고, 기대 출력 파일까지 갱신해야 했습니다.
- **조용한 PR은 정중하게 한 번 알립니다.** 일주일 뒤 리마인드를 남기자 하루 안에 리뷰어가 지정됐습니다.

## 스스로 설명해보기

면접에서 이 PR에 대해 나올 만한 질문입니다. 답을 펼치기 전에 먼저 말로 설명해 보세요.

<details>
<summary><b>왜 오류 메시지에 URL을 넣어야 했나요?</b></summary>

discovery 오류는 GatewayExtension을 참조하는 모든 TrafficPolicy의 `status`에 찍힙니다. IdP가 여러 개인 클러스터에서는 `status`만 보고 어느 IdP가 실패했는지 알 수 있어야, 운영자가 로그를 뒤지지 않고 바로 원인을 찾습니다.

</details>

<details>
<summary><b>비밀번호를 왜 가려야 하나요? 누가 이 메시지를 보나요?</b></summary>

`status`는 그 리소스를 읽을 권한이 있는 사람이면 누구나 볼 수 있고, 로그는 로그 수집 시스템을 통해 더 넓게 퍼집니다. issuer URI에 비밀번호가 들어 있으면 그대로 노출되니, 표시하는 모든 곳에서 가려야 합니다.

</details>

<details>
<summary><b>url.Redacted()는 무엇을 가리고 무엇을 남기나요?</b></summary>

비밀번호만 `xxxxx`로 바꾸고, 사용자 이름·호스트·경로·쿼리는 그대로 둡니다. 이슈에서 제안한 방식이 이 함수였고, 쿼리를 남기는 것도 의도한 동작입니다.

</details>

<details>
<summary><b>client.Do에서 나는 오류는 왜 그대로 뒀나요?</b></summary>

Go의 HTTP 클라이언트가 이미 `*url.Error`로 URL을 넣고, 비밀번호도 `***`로 가려줍니다. 여기에 URL을 또 붙이면 한 메시지에 두 번 나옵니다. 이슈의 "통신 실패에는 URL을 정확히 한 번" 기준에 맞추려고 건드리지 않았고, 이 동작은 통신 실패 테스트로 직접 확인했습니다.

</details>

<details>
<summary><b>오류 문자열을 바꾸면 KRT 재계산이 늘어나지 않나요?</b></summary>

kgateway는 이전 결과와 새 결과의 오류 문자열이 같은지 비교해 다를 때만 다시 계산합니다(`sameOutcome`). URL은 issuer마다 고정이라 같은 실패가 반복되면 문자열도 같습니다. 그래서 재계산이 늘지 않습니다. 이슈 작성자도 같은 점을 짚었습니다.

</details>

<details>
<summary><b>쿼리 문자열을 남긴 이유는요? 반대 의견은 없을까요?</b></summary>

Azure AD B2C는 `?p=<policy>`로 로그인 정책을 구분해서, 쿼리가 있어야 어느 정책이 실패했는지 알 수 있습니다. 반대로 어떤 IdP는 쿼리에 민감한 값을 넣을 수도 있습니다. 그래서 혼자 정하지 않고 선점 코멘트로 먼저 의견을 물었고, 지우자는 답이 오면 한 줄로 바꿀 수 있게 해 두었습니다.

</details>

<details>
<summary><b>통신 실패는 테스트에서 어떻게 만들었나요?</b></summary>

`httptest` 서버를 띄워 주소를 얻은 뒤 곧바로 닫았습니다. 그 주소로 요청하면 연결이 거부됩니다. 재시도가 5번 일어나서 이 케이스만 1.5초쯤 걸립니다.

</details>

<details>
<summary><b>5xx 오류에서 URL이 여러 번 나오는 건 왜 고치지 않았나요?</b></summary>

retry-go가 시도마다의 오류를 모두 이어 붙이기 때문입니다. `retry.LastErrorOnly(true)`로 줄일 수 있지만, 캐시되는 오류 메시지가 바뀌는 별도의 결정입니다. 이슈 범위를 넘어서서 PR 설명에 적어 메인테이너가 판단하게 했습니다.

</details>

---

[← Phoenix #16549](Phoenix-16549) · [OpenLLMetry #4526·#4527 →](OpenLLMetry-4526)
