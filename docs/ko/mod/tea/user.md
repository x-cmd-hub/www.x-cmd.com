---
url: /ko/mod/tea/user.md
---
# x tea user

사용자 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | 사용자 정보 표시 |
| [x tea user repo](#x-tea-user-repo) | 사용자 저장소 관리 |
| [x tea user email](#x-tea-user-email) | 현재 사용자 이메일 나열 |


### x tea user info

사용자 정보 표시


- **예시**:

현재 사용자 정보 표시

```sh
x tea user info
```

&lt;username&gt; 사용자 정보 표시

```sh
x tea user info <username>
```

- **사용법**:

```sh
x tea user info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 |


### x tea user repo

사용자 저장소 관리


- **예시**:

대화형 UI 로 현재 사용자의 저장소 나열

```sh
x tea user repo ls
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | 대화형 UI 로 사용자 저장소 보기 |
| [x tea user repo ll](#x-tea-user-repo-ll) | 사용자 저장소 나열 |
| [x tea user repo create](#x-tea-user-repo-create) | 현재 사용자 저장소 만들기 |


### x tea user repo ls

대화형 UI 로 사용자 저장소 보기


- **사용법**:

```sh
x tea user repo ls
```

### x tea user repo ll

사용자 저장소 나열


- **사용법**:

```sh
x tea user repo ll
```

### x tea user repo create

현재 사용자 저장소 만들기


- **사용법**:

```sh
x tea user repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x tea user email

현재 사용자 이메일 나열


- **사용법**:

```sh
x tea user email
```