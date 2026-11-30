---
url: /ko/mod/gt/avatar.md
---
# x gt avatar

사용자 주소록 관리

## 예시

사용자 &lt;user_path&gt; 를 현재 세션의 주소록에 추가
주소록 &lt;user_path&gt; 에 기록된 &lt;key&gt; 를 사용하여 사용자를 저장소 공동 작업자로 추가합니다


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | 현재 세션의 모든 주소록 나열 |
| [x gt avatar add](#x-gt-avatar-add) | 주소록에서 키와 값을 추가하거나 편집합니다 |
| [x gt avatar get](#x-gt-avatar-get) | 키로 주소록 레코드의 값 가져오기 |


### x gt avatar ls

현재 세션의 모든 주소록 나열


- **사용법**:

```sh
x gt avatar ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--raw` | 출력 형식을 키=값으로 지정 |


### x gt avatar add

주소록에서 키와 값을 추가하거나 편집합니다


- **사용법**:

```sh
x gt avatar add|put <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
| `#2` | 주소록 값 |


### x gt avatar get

키로 주소록 레코드의 값 가져오기


- **사용법**:

```sh
x gt avatar get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
