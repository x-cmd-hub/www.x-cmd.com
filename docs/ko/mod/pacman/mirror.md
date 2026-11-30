---
url: /ko/mod/pacman/mirror.md
---
# x pacman mirror

pacman이 현재 사용하는 미러를 표시하거나 변경

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | 사용 가능한 미러 소스 나열 |
| [x pacman mirror current](#x-pacman-mirror-current) | 현재 미러 소스 URL 가져오기 |
| [x pacman mirror set](#x-pacman-mirror-set) | 미러 소스 설정 - 현재 미러 소스에서 하나를 선택한 뒤 설정합니다 |
| [x pacman mirror unset](#x-pacman-mirror-unset) | 미러 설정 복원 |


### x pacman mirror ls

사용 가능한 미러 소스 나열


- **사용법**:

```sh
x pacman mirror ls
```

### x pacman mirror current

현재 미러 소스 URL 가져오기


- **사용법**:

```sh
x pacman mirror current
```

### x pacman mirror set

미러 소스 설정 - 현재 미러 소스에서 하나를 선택한 뒤 설정합니다


- **사용법**:

```sh
x pacman mirror set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스 이름 |


### x pacman mirror unset

미러 설정 복원


- **사용법**:

```sh
x pacman mirror unset
```