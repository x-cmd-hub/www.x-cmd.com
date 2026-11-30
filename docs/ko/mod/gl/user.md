---
url: /ko/mod/gl/user.md
---
# x gl user

사용자 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | 사용자 정보를 표시합니다 |
| [x gl user email](#x-gl-user-email) | 현재 사용자의 이메일 주소 가져오기 |
| [x gl user ssh](#x-gl-user-ssh) | 사용자 SSH 키 관리 |
| [x gl user gpg](#x-gl-user-gpg) | 사용자 GPG 키 관리 |
| [x gl user repo](#x-gl-user-repo) | 사용자 저장소 관리 |


### x gl user info

사용자 정보를 표시합니다


- **사용법**:

```sh
x gl user info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; 또는 .id=&lt;user_id&gt; (비어 있으면 현재 사용자) |


### x gl user email

현재 사용자의 이메일 주소 가져오기


- **사용법**:

```sh
x gl user email
```

### x gl user ssh

사용자 SSH 키 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | 사용자의 공개 SSH 키 목록 표시 |
| [x gl user ssh info](#x-gl-user-ssh-info) | 공개 SSH 키 정보를 출력합니다 |
| [x gl user ssh create](#x-gl-user-ssh-create) | 사용자를 위한 공개 SSH 키 만들기 |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | 사용자의 공개 SSH 키 삭제 |


### x gl user ssh ls

사용자의 공개 SSH 키 목록 표시


- **사용법**:

```sh
x gl user ssh ls
```

### x gl user ssh info

공개 SSH 키 정보를 출력합니다


- **사용법**:

```sh
x gl user ssh info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | SSH 키 ID |


### x gl user ssh create

사용자를 위한 공개 SSH 키 만들기


- **사용법**:

```sh
x gl user ssh create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 공개 SSH 키. stdin ("-") |


### x gl user ssh rm

사용자의 공개 SSH 키 삭제


- **사용법**:

```sh
x gl user ssh rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | SSH 키 ID |


### x gl user gpg

사용자 GPG 키 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | 사용자의 GPG 키 목록 표시 |
| [x gl user gpg info](#x-gl-user-gpg-info) | GPG 키 정보를 출력합니다 |
| [x gl user gpg create](#x-gl-user-gpg-create) | 사용자를 위한 GPG 키 만들기 |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | 사용자의 GPG 키 삭제 |


### x gl user gpg ls

사용자의 GPG 키 목록 표시


- **사용법**:

```sh
x gl user gpg ls
```

### x gl user gpg info

GPG 키 정보를 출력합니다


- **사용법**:

```sh
x gl user gpg info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | GPG 키 ID |


### x gl user gpg create

사용자를 위한 GPG 키 만들기


- **사용법**:

```sh
x gl user gpg create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | GPG 키. stdin ("-") |


### x gl user gpg rm

사용자의 GPG 키 삭제


- **사용법**:

```sh
x gl user gpg rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | GPG 키 ID |


### x gl user repo

사용자 저장소 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | 사용자의 저장소 목록 표시 |


### x gl user repo ls

사용자의 저장소 목록 표시


- **사용법**:

```sh
x gl user repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 경로 (기본값은 인증된 사용자) |
