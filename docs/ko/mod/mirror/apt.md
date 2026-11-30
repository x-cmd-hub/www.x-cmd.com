---
url: /ko/mod/mirror/apt.md
---
# x mirror apt

debian/ubuntu 용 apt 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror apt current](#x-mirror-apt-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror apt set](#x-mirror-apt-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror apt unset](#x-mirror-apt-unset) | 미러 구성을 복원하는 중 |


### x mirror apt ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror apt ls
```

### x mirror apt current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror apt current
```

### x mirror apt set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror apt set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror apt unset

미러 구성을 복원하는 중


- **사용법**:

```sh
x mirror apt unset
```