---
url: /ko/mod/id.md
---
# x id

색상화된 구조화 출력을 제공하는 강화된 `id` 명령.

UID, GID 및 그룹 소속을 읽기 쉬운 형식으로 표시합니다.

표시와 grep 필터링이 쉬우도록 출력을 구조화했습니다.



TTY를 자동으로 감지하고 출력이 파이프되면 색상을 비활성화합니다.

알 수 없는 옵션에는 기본 `id` 명령으로 대체합니다.


::: tip 출력 필드:
- uid: 사용자 ID 및 이름
- gid: 주 그룹 ID 및 이름
- groups: 모든 추가 그룹
:::


## 예시

현재 사용자의 UID, GID 및 그룹 표시 (색상 출력)

```sh
x id
```

특정 사용자의 신원 표시

```sh
x id root
```

인수와 함께 기본 id 명령 실행

```sh
x id --exec -u
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x id cat](/ko/mod/id/cat.md) | 형식화된 사용자 신원 표시 (기본값) |
| [x id uid](/ko/mod/id/uid.md) | 숫자 UID만 표시 |
| [x id uid_](/ko/mod/id/uid_.md) | UID 결과를 x_ 변수에 표시 |
| [x id gid](/ko/mod/id/gid.md) | 숫자 GID만 표시 |
| [x id gid_](/ko/mod/id/gid_.md) | GID 결과를 x_ 변수에 표시 |
