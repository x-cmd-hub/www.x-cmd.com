---
url: /ko/mod/mac/alias.md
---
# x mac alias

`x mac` 명령의 별칭 설정

## 예시

별칭 기능을 활성화하고 mcli로 설정하여 이후 mcli를 x mac 대신 사용

```sh
x mac alias enable mcli
```

별칭 기능을 활성화합니다. 매개변수를 제공하지 않으면 기본값은 m이며, 이후 m을 x mac 대신 사용할 수 있습니다

```sh
x mac alias enable
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | `x mac` 명령의 현재 별칭 상태 확인 |
| [x mac alias enable](#x-mac-alias-enable) | `x mac` 명령의 별칭을 설정하고 활성화 |
| [x mac alias disable](#x-mac-alias-disable) | 설정한 별칭 비활성화 |


### x mac alias status

`x mac` 명령의 현재 별칭 상태 확인


- **사용법**:

```sh
x mac alias status
```

### x mac alias enable

`x mac` 명령의 별칭을 설정하고 활성화


- **사용법**:

```sh
x mac alias enable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 별칭 |


### x mac alias disable

설정한 별칭 비활성화


- **사용법**:

```sh
x mac alias disable
```