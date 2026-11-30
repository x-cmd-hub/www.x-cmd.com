---
url: /ko/mod/gh/avatar.md
---
# x gh avatar

사용자 주소록 관리

## 예시

사용자 &lt;user_path&gt; 를 현재 세션의 주소록에 추가
주소록 &lt;user_path&gt; 에 기록된 &lt;key&gt; 를 사용해 사용자를 저장소 공동 작업자로 추가


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | 현재 세션에 기록된 모든 주소록 나열 |
| [x gh avatar add](#x-gh-avatar-add) | 주소록에 키와 값을 추가하거나 수정 |
| [x gh avatar get](#x-gh-avatar-get) | 키로 주소록 레코드의 값 가져오기 |


### x gh avatar ls

현재 세션에 기록된 모든 주소록 나열


- **사용법**:

```sh
x gh avatar ls
```

### x gh avatar add

주소록에 키와 값을 추가하거나 수정


- **사용법**:

```sh
x gh avatar add|put <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
| `#2` | 주소록 값 |


### x gh avatar get

키로 주소록 레코드의 값 가져오기


- **사용법**:

```sh
x gh avatar get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
