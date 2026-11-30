---
url: /ko/mod/mirror/pip.md
---
# x mirror pip

Python 개발용 pip 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror pip ls](#x-mirror-pip-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror pip set](#x-mirror-pip-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror pip current](#x-mirror-pip-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror pip unset](#x-mirror-pip-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror pip ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror pip ls
```

### x mirror pip set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror pip set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror pip current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror pip current
```

### x mirror pip unset

소스를 원래 공식 소스로 되돌립니다


- **사용법**:

```sh
x mirror pip unset
```