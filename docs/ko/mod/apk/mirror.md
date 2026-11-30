---
url: /ko/mod/apk/mirror.md
---
# x apk mirror

debian/ubuntu용 apk 미러를 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | 사용 가능한 미러 소스 나열 |
| [x apk mirror current](#x-apk-mirror-current) | 현재 미러 소스 url 가져오기 |
| [x apk mirror set](#x-apk-mirror-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 후 설정합니다 |
| [x apk mirror unset](#x-apk-mirror-unset) | 소스를 기본 공식 소스로 재설정합니다 |


### x apk mirror ls

사용 가능한 미러 소스 나열


- **사용법**:

```sh
x apk mirror ls
```

### x apk mirror current

현재 미러 소스 url 가져오기


- **사용법**:

```sh
x apk mirror current
```

### x apk mirror set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 후 설정합니다


- **사용법**:

```sh
x apk mirror set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스 이름 |


### x apk mirror unset

소스를 기본 공식 소스로 재설정합니다


- **사용법**:

```sh
x apk mirror unset
```