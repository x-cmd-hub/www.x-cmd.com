---
url: /ko/mod/gh/repo-collaborator.md
---
# x gh repo collaborator

저장소 협업자 관리

## 예시

&lt;owner&gt;/&lt;repo&gt; 저장소의 협업자 나열

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

&lt;user&gt; 를 &lt;org&gt;/&lt;repo&gt; 의 협업자로 추가 (권한은 push)

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | 대화형 UI로 저장소 협업자 표시 |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | 저장소 협업자 나열 |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | 저장소에 협업자 추가 |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | 저장소 협업자 역할 수정 |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | 저장소에서 협업자 제거 |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | 저장소 초대 관리 |


### x gh repo collaborator ls

대화형 UI로 저장소 협업자 표시


- **사용법**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

저장소 협업자 나열


- **예시**:

현재 사용자의 저장소 협업자 나열

```sh
x gh repo collaborator ll --repo <repo>
```

조직 저장소 &lt;org_path&gt;/&lt;repo&gt; 의 협업자 나열 및 표시

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **사용법**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

저장소에 협업자 추가


- **예시**:

&lt;user&gt; 를 &lt;org&gt;/&lt;repo&gt; 의 협업자로 추가 (권한은 push)

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **사용법**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |
| `#n` | 사용자 로그인 경로 |


### x gh repo collaborator edit

저장소 협업자 역할 수정


- **예시**:

&lt;org&gt;/&lt;repo&gt; 에서 &lt;user&gt; 의 push 권한 수정

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **사용법**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x gh repo collaborator rm

저장소에서 협업자 제거


- **사용법**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |
| `#n` | 사용자 로그인 경로 |


### x gh repo collaborator invitation

저장소 초대 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | 저장소 또는 현재 사용자의 초대 나열 |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | 저장소 초대 권한 수정 |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | 사용자 초대 수락 |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | 사용자 초대 거절 |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | 저장소가 보낸 초대 취소 |


### x gh repo collaborator invitation ls

저장소 또는 현재 사용자의 초대 나열


- **사용법**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

저장소 초대 권한 수정


- **사용법**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 초대 ID (`x gh repo collaborator invitation ls` 로 조회) |


### x gh repo collaborator invitation accept

사용자 초대 수락


- **사용법**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 초대 ID (`x gh repo collaborator invitation ls` 로 조회) |
| `#n` | 초대 ID |


### x gh repo collaborator invitation rm

사용자 초대 거절


- **사용법**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 초대 ID (`x gh repo collaborator invitation ls` 로 조회) |
| `#n` | 초대 ID |


### x gh repo collaborator invitation cancel

저장소가 보낸 초대 취소


- **사용법**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 초대 ID (`x gh repo collaborator invitation ls` 로 조회) |
| `#n` | 초대 ID |
