---
url: /ko/mod/fjo/user.md
---
# x fjo user

사용자 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | 사용자 정보를 표시합니다 |
| [x fjo user repo](#x-fjo-user-repo) | 사용자 저장소 관리 |
| [x fjo user email](#x-fjo-user-email) | 현재 사용자의 이메일 주소를 나열합니다 |


### x fjo user info

사용자 정보를 표시합니다


- **예시**:

현재 사용자 정보를 표시합니다

```sh
x fjo user info
```

&lt;username&gt; 사용자 정보를 표시합니다

```sh
x fjo user info <username>
```

- **사용법**:

```sh
x fjo user info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 |


### x fjo user repo

사용자 저장소 관리


- **예시**:

대화형 UI로 현재 사용자의 저장소를 나열합니다

```sh
x fjo user repo ls
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | 대화형 UI로 사용자 저장소 보기 |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | 사용자 저장소를 나열합니다 |
| [x fjo user repo create](#x-fjo-user-repo-create) | 현재 사용자를 위한 저장소를 만듭니다 |


### x fjo user repo ls

대화형 UI로 사용자 저장소 보기


- **사용법**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

사용자 저장소를 나열합니다


- **사용법**:

```sh
x fjo user repo ll
```

### x fjo user repo create

현재 사용자를 위한 저장소를 만듭니다


- **사용법**:

```sh
x fjo user repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x fjo user email

현재 사용자의 이메일 주소를 나열합니다


- **사용법**:

```sh
x fjo user email
```