---
url: /ko/mod/hub/login.md
---
# x hub login

로그인/계정 등록


::: tip
비차단 로그인: 출력된 URL을 사용자에게 보내 인가받습니다. TOKEN과 로컬 설정은 이미 준비되어 있으며, 인가 후(최대 60초) API와 x hub 하위 명령을 바로 사용할 수 있습니다. 그 전에는 401 token_not_active 시 재시도하면 됩니다.
:::


## 예시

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

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | 브라우저를 열어 로그인 및 인가 |
| [x hub login wxqr](#x-hub-login-wxqr) | 터미널 내 WeChat QR 코드, 스캔하여 로그인 |
| [x hub login email](#x-hub-login-email) | 이메일 인증 로그인(연결된 이메일 필요) |
| [x hub login agent](#x-hub-login-agent) | 비차단: URL과 TOKEN을 출력한 후 설정을 저장하고 즉시 종료합니다. 출력된 HINT를 따르세요 |


### x hub login website

브라우저를 열어 로그인 및 인가


- **사용법**:

```sh
x hub login website
```

### x hub login wxqr

터미널 내 WeChat QR 코드, 스캔하여 로그인


- **사용법**:

```sh
x hub login wxqr
```

### x hub login email

이메일 인증 로그인(연결된 이메일 필요)


- **사용법**:

```sh
x hub login email
```

### x hub login agent

비차단: URL과 TOKEN을 출력한 후 설정을 저장하고 즉시 종료합니다. 출력된 HINT를 따르세요


- **사용법**:

```sh
x hub login agent
```