---
url: /ko/mod/cb/avatar.md
---
# x cb avatar

사용자 주소록 관리

## 예시

사용자 &lt;user_path&gt; 를 현재 세션의 주소록에 추가하기

```sh
x cb avatar add <key> <user_path>
```

&lt;key&gt; 를 사용하여 주소록에 &lt;user_path&gt; 로 저장된 사용자를 저장소 공동 작업자로 추가하기

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | 현재 세션 기록의 모든 주소록을 나열한다 |
| [x cb avatar add](#x-cb-avatar-add) | 주소록에 키와 값을 추가하거나 편집한다 |
| [x cb avatar get](#x-cb-avatar-get) | 키로 주소록 레코드의 값을 가져온다 |


### x cb avatar ls

현재 세션 기록의 모든 주소록을 나열한다


- **사용법**:

```sh
x cb avatar ls
```

### x cb avatar add

주소록에 키와 값을 추가하거나 편집한다


- **사용법**:

```sh
x cb avatar add|put <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
| `#2` | 주소록 값 |


### x cb avatar get

키로 주소록 레코드의 값을 가져온다


- **사용법**:

```sh
x cb avatar get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
