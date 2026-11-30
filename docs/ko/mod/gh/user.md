---
url: /ko/mod/gh/user.md
---
# x gh user

사용자 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | 사용자 정보를 표시합니다 |
| [x gh user email](#x-gh-user-email) | 현재 사용자의 이메일 주소 목록 |
| [x gh user issue](#x-gh-user-issue) | 사용자 이슈 목록 |
| [x gh user repo](#x-gh-user-repo) | 사용자 저장소 관리 |
| [x gh user ssh](#x-gh-user-ssh) | 사용자 공개 SSH 키 관리 |
| [x gh user gpg](#x-gh-user-gpg) | 사용자 GPG 키 관리 |


### x gh user info

사용자 정보를 표시합니다


- **예시**:

현재 사용자 정보를 표시합니다

```sh
x gh user info
```

&lt;username&gt; 사용자 정보를 표시합니다

```sh
x gh user info <username>
```

- **사용법**:

```sh
x gh user info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 이름 |


### x gh user email

현재 사용자의 이메일 주소 목록


- **사용법**:

```sh
x gh user email
```

### x gh user issue

사용자 이슈 목록


- **사용법**:

```sh
x gh user issue
```

### x gh user repo

사용자 저장소 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | 대화형 UI로 사용자의 저장소를 표시합니다 |
| [x gh user repo ll](#x-gh-user-repo-ll) | 사용자 저장소 목록 |
| [x gh user repo create](#x-gh-user-repo-create) | 현재 사용자의 저장소 생성 |


### x gh user repo ls

대화형 UI로 사용자의 저장소를 표시합니다


- **사용법**:

```sh
x gh user repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 이름 |


### x gh user repo ll

사용자 저장소 목록


- **예시**:

현재 사용자의 저장소 목록

```sh
x gh user repo ls
```

사용자 &lt;username&gt;의 저장소 목록

```sh
x gh user repo ls <username>
```

- **사용법**:

```sh
x gh user repo ll <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 이름 |


### x gh user repo create

현재 사용자의 저장소 생성


- **사용법**:

```sh
x gh user repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x gh user ssh

사용자 공개 SSH 키 관리


- **예시**:

현재 사용자의 공개 SSH 키 목록

```sh
x gh user ssh ls
```

stdin으로 공개 키를 전달하여 공개 SSH 키 생성

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | 사용자의 공개 SSH 키 목록 |
| [x gh user ssh create](#x-gh-user-ssh-create) | 사용자의 공개 SSH 키 생성 |
| [x gh user ssh info](#x-gh-user-ssh-info) | 공개 SSH 키 정보를 출력합니다 |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | 사용자의 공개 SSH 키 제거 |


### x gh user ssh ls

사용자의 공개 SSH 키 목록


- **사용법**:

```sh
x gh user ssh ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름을 지정합니다. 기본값은 현재 사용자입니다. |


### x gh user ssh create

사용자의 공개 SSH 키 생성


- **예시**:

공개 SSH 키를 생성하며 키 제목은 &lt;title&gt;입니다

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

stdin으로 공개 키를 전달하여 공개 SSH 키 생성

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **사용법**:

```sh
x gh user ssh create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 공개 SSH 키, stdin '-' |


### x gh user ssh info

공개 SSH 키 정보를 출력합니다


- **사용법**:

```sh
x gh user ssh info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 공개 SSH 키의 ID (`x gh user ssh ls`로 확인) |


### x gh user ssh rm

사용자의 공개 SSH 키 제거


- **사용법**:

```sh
x gh user ssh rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 공개 SSH 키의 ID (`x gh user ssh ls`로 확인) |


### x gh user gpg

사용자 GPG 키 관리


- **예시**:

현재 사용자의 GPG 키 목록

```sh
x gh user gpg ls
```

stdin 파이프라인을 사용해 현재 사용자에게 GPG 키 추가

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | 사용자의 GPG 키 목록 |
| [x gh user gpg create](#x-gh-user-gpg-create) | 사용자의 GPG 키 생성 |
| [x gh user gpg info](#x-gh-user-gpg-info) | GPG 키 정보를 출력합니다 |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | 사용자의 GPG 키 제거 |


### x gh user gpg ls

사용자의 GPG 키 목록


- **사용법**:

```sh
x gh user gpg ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름을 지정합니다. 기본값은 현재 사용자입니다. |


### x gh user gpg create

사용자의 GPG 키 생성



::: tip * 새 GPG 키 생성에 관하여:
https://docs.github.com/ko/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* ASCII-armored 형식입니다. 예: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **예시**:

현재 사용자에게 GPG 키 추가

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

stdin 파이프라인을 사용해 현재 사용자에게 GPG 키 추가

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **사용법**:

```sh
x gh user gpg create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | ASCII-armored 형식의 GPG 키. stdin(-) |


### x gh user gpg info

GPG 키 정보를 출력합니다


- **사용법**:

```sh
x gh user gpg info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | GPG 키의 ID (`x gh user gpg ls`로 확인) |


### x gh user gpg rm

사용자의 GPG 키 제거


- **사용법**:

```sh
x gh user gpg rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | GPG 키의 ID (`x gh user gpg ls`로 확인) |
