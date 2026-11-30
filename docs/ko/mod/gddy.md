---
url: /ko/mod/gddy.md
---
# x gddy

터미널 명령으로 Godaddy 웹사이트 관리


::: tip Godaddy API 키와 시크릿 키 획득: https://developer.godaddy.com/keys
- 대화형 환경에서는 `x gddy init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x gddy --cfg key=<key> secret=<secret>` 명령을 실행하여 액세스 토큰을 추가할 수도 있습니다.
- - production 환경의 키와 시크릿을 설정하십시오
- x gddy &lt;subcmd&gt;, subcmd 가 올바른 서브커맨드가 아니면 subcmd 를 도메인명으로 간주하고 x 가 사용 가능 여부를 확인합니다
:::


## 예시

현재 계정의 모든 도메인 목록 표시

```sh
x gddy domain ls
```

도메인 google.com 을 구매할 수 있는지 확인

```sh
x gddy search google.com
```

지정된 도메인 x-net.org 에 이름이 "hjj" 이고 데이터가 "114.34.18.48" 인 DNS 레코드 추가

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

지정된 도메인 x-net.org 에서 이름이 "hjj" 인 DNS 레코드 제거

```sh
x gddy domain record rm --name hjj  x-net.org
```

지정된 도메인 x-net.org 에서 이름이 "hjj" 인 DNS 레코드를 제거합니다

```sh
x gddy domain info x-net.org
```
## 소개



gddy 모듈은 X-CMD가 Godaddy API를 감싼 것으로, posix shell, awk, curl로 구현했습니다.



## 기능 개요



gddy 모듈은 주로 도메인 정보 조회와 도메인 DNS 레코드 관리에 자주 쓰이는 기능을 제공합니다. DNS 설정 추가, 삭제, 수정을 포함합니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gddy domain](/ko/mod/gddy/domain.md) | 도메인 관리 |
| [x gddy search](/ko/mod/gddy/search.md) | 지정된 도메인을 사용할 수 있는지 확인 (이 API 를 사용하려면 계정 아래에 최소 20개의 도메인이 필요) |
| [x gddy init](/ko/mod/gddy/init.md) | 설정 초기화 |
| [x gddy --cfg](/ko/mod/gddy/--cfg.md) | godaddy 설정 관리 |
