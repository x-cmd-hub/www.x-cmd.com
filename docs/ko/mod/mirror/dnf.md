---
url: /ko/mod/mirror/dnf.md
---
# x mirror dnf

dnf 용 dnf 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror dnf current](#x-mirror-dnf-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror dnf set](#x-mirror-dnf-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror dnf unset](#x-mirror-dnf-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror dnf ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror dnf ls
```

### x mirror dnf current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror dnf current
```

### x mirror dnf set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror dnf set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror dnf unset

소스를 원래 공식 소스로 되돌립니다


- **사용법**:

```sh
x mirror dnf unset
```