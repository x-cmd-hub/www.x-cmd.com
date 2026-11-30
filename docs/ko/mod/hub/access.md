---
url: /ko/mod/hub/access.md
---
# x hub access

접근 제어 — 파일을 공개로 설정하거나 특정 사용자에게 접근 권한 부여

## 예시

클라우드 파일을 공개적으로 액세스 가능하게 만들기

```sh
x hub access set --public <path>
```

사용자에게 클라우드 파일 액세스 권한 부여

```sh
x hub access set --user <username> <path>
```

여러 사용자(쉼표 구분)에게 클라우드 파일 액세스 권한 부여

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

소유자 외의 모든 파일 액세스 권한 제거

```sh
x hub access unset <path>
```

특정 사용자의 액세스 권한 취소

```sh
x hub access unset --user <username> <path>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | 파일 액세스 권한 설정 (공개 또는 특정 사용자) |
| [x hub access unset](#x-hub-access-unset) | 액세스 권한 취소; --user 없이 모든 소유자 외 사용자를, --user와 함께 특정 사용자를 제거 |


### x hub access set

파일 액세스 권한 설정 (공개 또는 특정 사용자)


- **사용법**:

```sh
x hub access set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 클라우드 파일 경로 |


### x hub access unset

액세스 권한 취소; --user 없이 모든 소유자 외 사용자를, --user와 함께 특정 사용자를 제거


- **사용법**:

```sh
x hub access unset <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` |  |
