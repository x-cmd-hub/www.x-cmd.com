---
url: /ko/mod/hub/account.md
---
# x hub account

계정 관리 — 정보 보기, 이름 변경, 연결, 플랜 업그레이드

## 예시

계정 정보 보기 (이름, 지역, 이메일, 플랜, 저장소 사용량)

```sh
x hub account info
```

계정 로그인/가입

```sh
x hub account login
```

이메일로 로그인

```sh
x hub account login email <email>
```

계정 이름 변경

```sh
x hub account rename <new_name>
```

이메일 연결

```sh
x hub account bind email <email>
```

계정 플랜 업그레이드

```sh
x hub account upgrade --plan <plan>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | 계정 로그인/가입, 없으면 자동 가입 |
| [x hub account logout](#x-hub-account-logout) | 계정 로그아웃, 로컬 토큰과 키 삭제 |
| [x hub account info](#x-hub-account-info) | 계정 정보(이름, 지역, 이메일, 플랜)와 클라우드 스토리지 사용량 보기 |
| [x hub account rename](#x-hub-account-rename) | 계정 이름 변경 |
| [x hub account upgrade](#x-hub-account-upgrade) | 계정 플랜 업그레이드 (starter / pro, 월간 또는 연간) |
| [x hub account bind](#x-hub-account-bind) | 이메일 연결, 연결 후 이메일로 로그인할 수 있습니다 |
| [x hub account delete](#x-hub-account-delete) | 계정 삭제(되돌릴 수 없음) |


### x hub account login

계정 로그인/가입, 없으면 자동 가입



::: tip AI 에이전트 로그인 흐름:
1. `x hub login` 실행
2. 출력에서 URL=xxx 읽기
3. URL을 사용자에게 보내고 브라우저에서 열어 인가를 완료하도록 요청 (사용자가 확인을 회신할 필요 없음, 프로그램이 자동으로 폴링함)
4. 출력에 STATUS=success 가 나타날 때까지 대기. 이는 로그인이 성공했다는 의미

폴링이 시간 초과되거나 중단되면(STATUS=timeout), 사용자가 인가를 완료한 뒤

`x hub login verify` 를 실행하여 다시 확인: STATUS=success 는 로그인 성공,

STATUS=pending 는 브라우저 인가가 아직 완료되지 않았음을 의미.
:::


- **예시**:

계정 로그인/등록, AI 에이전트가 직접 실행하면 됩니다

```sh
x hub login
```

GitHub로 로그인

```sh
x hub login github
```

이메일로 로그인

```sh
x hub login email <email>
```

위챗으로 로그인하고 만료 시간 지정 (예: 1d, 7d)

```sh
x hub login --expire <duration> wechat
```

만료 시간과 지역을 지정하여 이메일로 로그인

```sh
x hub login --expire <duration> --region <region> email <email>
```

로그인 완료 여부를 수동으로 확인 (자동 폴링 종료 후 다시 확인)

```sh
x hub login verify
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | 위챗 QR 코드로 로그인 |
| [x hub account login wechat](#x-hub-account-login-wechat) | 웹 페이지를 통한 위챗 로그인 |
| [x hub account login github](#x-hub-account-login-github) | 웹 페이지를 통한 GitHub 로그인 |
| [x hub account login email](#x-hub-account-login-email) | 이메일 로그인 (먼저 이메일을 연결해야 합니다) |
| [x hub account login verify](#x-hub-account-login-verify) | 로그인 완료 여부를 수동으로 확인 (자동 폴링 종료 후 사용) |


### x hub account login wxqr

위챗 QR 코드로 로그인


- **사용법**:

```sh
x hub account login wxqr
```

### x hub account login wechat

웹 페이지를 통한 위챗 로그인


- **사용법**:

```sh
x hub account login wechat
```

### x hub account login github

웹 페이지를 통한 GitHub 로그인


- **사용법**:

```sh
x hub account login github
```

### x hub account login email

이메일 로그인 (먼저 이메일을 연결해야 합니다)


- **사용법**:

```sh
x hub account login email
```

### x hub account login verify

로그인 완료 여부를 수동으로 확인 (자동 폴링 종료 후 사용)


- **사용법**:

```sh
x hub account login verify <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 로그인 티켓 (선택 사항, 기본값은 마지막 폴링의 티켓) |


### x hub account logout

계정 로그아웃, 로컬 토큰과 키 삭제


- **사용법**:

```sh
x hub account logout
```

### x hub account info

계정 정보(이름, 지역, 이메일, 플랜)와 클라우드 스토리지 사용량 보기


- **사용법**:

```sh
x hub account info
```

### x hub account rename

계정 이름 변경


- **사용법**:

```sh
x hub account rename <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 새 계정 이름 [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

계정 플랜 업그레이드 (starter / pro, 월간 또는 연간)


- **사용법**:

```sh
x hub account upgrade
```

### x hub account bind

이메일 연결, 연결 후 이메일로 로그인할 수 있습니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | 이메일 연결 |


### x hub account bind email

이메일 연결


- **사용법**:

```sh
x hub account bind email <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이메일 주소 |


### x hub account delete

계정 삭제(되돌릴 수 없음)


- **사용법**:

```sh
x hub account delete
```