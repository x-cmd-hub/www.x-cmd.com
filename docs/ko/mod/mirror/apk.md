---
url: /ko/mod/mirror/apk.md
---
# x mirror apk

alpine 용 apk 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror apk current](#x-mirror-apk-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror apk set](#x-mirror-apk-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror apk unset](#x-mirror-apk-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror apk ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror apk ls
```

### x mirror apk current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror apk current
```

### x mirror apk set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror apk set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror apk unset

소스를 원래 공식 소스로 되돌립니다


- **사용법**:

```sh
x mirror apk unset
```