---
url: /ko/mod/gl/avatar.md
---
# x gl avatar

사용자 주소록 관리

## 예시

사용자 &lt;user_id&gt;를 현재 세션의 주소록에 추가
주소록 &lt;key&gt;에 기록된 사용자 &lt;user_id&gt;를 저장소 멤버로 추가


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | 현재 세션 기록의 모든 주소록 나열 |
| [x gl avatar add](#x-gl-avatar-add) | 주소록에 키와 값 추가 또는 편집 |
| [x gl avatar get](#x-gl-avatar-get) | 키로 주소록 레코드의 값 가져오기 |


### x gl avatar ls

현재 세션 기록의 모든 주소록 나열


- **사용법**:

```sh
x gl avatar ls
```

### x gl avatar add

주소록에 키와 값 추가 또는 편집


- **사용법**:

```sh
x gl avatar add|put <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
| `#2` | 주소록 값 |


### x gl avatar get

키로 주소록 레코드의 값 가져오기


- **사용법**:

```sh
x gl avatar get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 주소록 키 |
