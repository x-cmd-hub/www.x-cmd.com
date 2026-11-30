---
url: /ko/mod/cb/user.md
---
# x cb user

사용자 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | 사용자 정보를 표시합니다 |
| [x cb user repo](#x-cb-user-repo) | 사용자 저장소 관리 |
| [x cb user email](#x-cb-user-email) | 현재 사용자의 이메일 주소를 나열합니다 |


### x cb user info

사용자 정보를 표시합니다


- **예시**:

현재 사용자 정보를 표시합니다

```sh
x cb user info
```

&lt;username&gt; 사용자 정보를 표시합니다

```sh
x cb user info <username>
```

- **사용법**:

```sh
x cb user info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 |


### x cb user repo

사용자 저장소 관리


- **예시**:

대화형 UI를 사용하여 현재 사용자의 저장소를 나열합니다

```sh
x cb user repo ls
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | 대화형 UI로 사용자 저장소 보기 |
| [x cb user repo ll](#x-cb-user-repo-ll) | 사용자 저장소 나열 |
| [x cb user repo create](#x-cb-user-repo-create) | 현재 사용자용 저장소를 만듭니다 |


### x cb user repo ls

대화형 UI로 사용자 저장소 보기


- **사용법**:

```sh
x cb user repo ls
```

### x cb user repo ll

사용자 저장소 나열


- **사용법**:

```sh
x cb user repo ll
```

### x cb user repo create

현재 사용자용 저장소를 만듭니다


- **사용법**:

```sh
x cb user repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x cb user email

현재 사용자의 이메일 주소를 나열합니다


- **사용법**:

```sh
x cb user email
```