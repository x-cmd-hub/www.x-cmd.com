---
url: /ko/mod/mac/tidsudo.md
---
# x mac tidsudo

sudo 인증을 위한 TouchID 지원 관리

## 예시

sudo 인증에 지문 (TouchID) 을 사용하고, 실패 시 비밀번호 인증으로 대체한다

```sh
x mac tidsudo enable
```

현재 TouchID 인증 상태 확인

```sh
x mac tidsudo status
```

sudo 인증을 위해 TouchID를 비활성화하고 비밀번호 인증만으로 되돌립니다

```sh
x mac tidsudo disable
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | sudo 인증을 위해 TouchID가 활성화되어 있는지 확인 |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | sudo 인증에 지문 (TouchID) 을 사용하고, 실패 시 비밀번호 인증으로 대체한다 |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | sudo 인증을 위해 TouchID를 비활성화하고 비밀번호 인증만으로 되돌립니다 |


### x mac tidsudo status

sudo 인증을 위해 TouchID가 활성화되어 있는지 확인


- **사용법**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

sudo 인증에 지문 (TouchID) 을 사용하고, 실패 시 비밀번호 인증으로 대체한다


- **사용법**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

sudo 인증을 위해 TouchID를 비활성화하고 비밀번호 인증만으로 되돌립니다


- **사용법**:

```sh
x mac tidsudo disable
```