---
url: /ko/mod/winget/mirror.md
---
# x winget mirror

winget의 미러 소스 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x winget mirror set](#x-winget-mirror-set) | winget의 미러 소스 설정 |
| [x winget mirror unset](#x-winget-mirror-unset) | 미러 소스 설정을 해제 |
| [x winget mirror ls](#x-winget-mirror-ls) | winget에서 사용할 수 있는 모든 미러 소스를 나열합니다 |
| [x winget mirror current](#x-winget-mirror-current) | winget의 현재 미러 소스를 표시합니다 |


### x winget mirror set

winget의 미러 소스 설정


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x winget mirror set ustc](#x-winget-mirror-set-ustc) | USTC 미러 소스를 설정합니다("ustc" 소스를 대체함) |


### x winget mirror set ustc

USTC 미러 소스를 설정합니다("ustc" 소스를 대체함)


- **사용법**:

```sh
x winget mirror set ustc
```

### x winget mirror unset

미러 소스 설정을 해제


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x winget mirror unset ustc](#x-winget-mirror-unset-ustc) | USTC 미러 소스를 재설정합니다 |
| [x winget mirror unset all](#x-winget-mirror-unset-all) | 모든 미러 소스를 강제로 재설정합니다 |


### x winget mirror unset ustc

USTC 미러 소스를 재설정합니다


- **사용법**:

```sh
x winget mirror unset ustc
```

### x winget mirror unset all

모든 미러 소스를 강제로 재설정합니다


- **사용법**:

```sh
x winget mirror unset all
```

### x winget mirror ls

winget에서 사용할 수 있는 모든 미러 소스를 나열합니다


- **사용법**:

```sh
x winget mirror ls
```

### x winget mirror current

winget의 현재 미러 소스를 표시합니다


- **사용법**:

```sh
x winget mirror current
```