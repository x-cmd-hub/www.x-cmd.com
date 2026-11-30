---
url: /ko/mod/mirror/gem.md
---
# x mirror gem

Ruby 개발용 gem 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror gem current](#x-mirror-gem-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror gem set](#x-mirror-gem-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror gem unset](#x-mirror-gem-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror gem ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror gem ls
```

### x mirror gem current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror gem current
```

### x mirror gem set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror gem set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror gem unset

소스를 원래 공식 소스로 되돌립니다


- **사용법**:

```sh
x mirror gem unset
```