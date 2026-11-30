---
url: /ko/mod/clawhub/account.md
---
# x clawhub account

계정 관리 (whoami/login/logout)

## 예시

로그인 여부 확인

```sh
x clawhub is-login
```

현재 로그인된 계정 정보 보기

```sh
x clawhub account whoami
```

토큰으로 로그인

```sh
x clawhub account login clh_xxxx
```

로그아웃하고 로컬 token 삭제

```sh
x clawhub account logout
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | 로그인 여부 확인 (로그인되어 있으면 0, 아니면 1 반환) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | 현재 로그인된 계정 정보 보기 |
| [x clawhub account login](#x-clawhub-account-login) | ClawHub 계정으로 로그인 |
| [x clawhub account logout](#x-clawhub-account-logout) | 계정 로그아웃, 로컬 token 삭제 |


### x clawhub account is-login

로그인 여부 확인 (로그인되어 있으면 0, 아니면 1 반환)


- **사용법**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

현재 로그인된 계정 정보 보기


- **사용법**:

```sh
x clawhub account whoami
```

### x clawhub account login

ClawHub 계정으로 로그인


- **예시**:

Bearer 토큰으로 ClawHub에 로그인

```sh
x clawhub login clh_xxxx
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Bearer 토큰으로 로그인 |


### x clawhub account login token

Bearer 토큰으로 로그인


- **사용법**:

```sh
x clawhub account login token <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | ClawHub Bearer 토큰 (clh_ 로 시작) |


### x clawhub account logout

계정 로그아웃, 로컬 token 삭제


- **사용법**:

```sh
x clawhub account logout
```