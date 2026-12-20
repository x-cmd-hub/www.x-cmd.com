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



::: tip
비차단 로그인: 출력된 URL을 사용자에게 보내 인가받습니다. TOKEN과 로컬 설정은 이미 준비되어 있으며, 인가 후(최대 60초) API와 x hub 하위 명령을 바로 사용할 수 있습니다. 그 전에는 401 token_not_active 시 재시도하면 됩니다.
:::


- **예시**:

계정 로그인/등록(통합 인증), AI 에이전트가 직접 실행하면 됩니다

```sh
x hub login
```

브라우저를 열어 로그인 인가(브라우저에서 GitHub/WeChat/이메일 선택 가능)

```sh
x hub login website
```

터미널에서 WeChat QR 코드로 바로 로그인(본인 인증, 동의 확인 페이지 없음)

```sh
x hub login wxqr
```

이메일 인증으로 바로 로그인(본인 인증, 동의 확인 페이지 없음)

```sh
x hub login email <email>
```

비차단 로그인: URL과 TOKEN을 출력하고 설정을 저장한 뒤 즉시 반환

```sh
x hub login agent
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | 브라우저를 열어 로그인 및 인가 |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | 터미널 내 WeChat QR 코드, 스캔하여 로그인 |
| [x hub account login email](#x-hub-account-login-email) | 이메일 인증 로그인(연결된 이메일 필요) |
| [x hub account login agent](#x-hub-account-login-agent) | 비차단: URL과 TOKEN을 출력한 후 설정을 저장하고 즉시 종료합니다. 출력된 HINT를 따르세요 |


### x hub account login website

브라우저를 열어 로그인 및 인가


- **사용법**:

```sh
x hub account login website
```

### x hub account login wxqr

터미널 내 WeChat QR 코드, 스캔하여 로그인


- **사용법**:

```sh
x hub account login wxqr
```

### x hub account login email

이메일 인증 로그인(연결된 이메일 필요)


- **사용법**:

```sh
x hub account login email
```

### x hub account login agent

비차단: URL과 TOKEN을 출력한 후 설정을 저장하고 즉시 종료합니다. 출력된 HINT를 따르세요


- **사용법**:

```sh
x hub account login agent
```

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