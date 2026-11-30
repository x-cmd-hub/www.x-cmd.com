---
url: /ko/mod/mirror/pacman.md
---
# x mirror pacman

pacman 용 pacman 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror pacman ls](#x-mirror-pacman-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror pacman current](#x-mirror-pacman-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror pacman set](#x-mirror-pacman-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror pacman unset](#x-mirror-pacman-unset) | 미러 구성을 복원하는 중 |


### x mirror pacman ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror pacman ls
```

### x mirror pacman current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror pacman current
```

### x mirror pacman set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror pacman set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror pacman unset

미러 구성을 복원하는 중


- **사용법**:

```sh
x mirror pacman unset
```