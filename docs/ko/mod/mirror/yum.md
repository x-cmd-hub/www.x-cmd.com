---
url: /ko/mod/mirror/yum.md
---
# x mirror yum

centos/redhat 용 yum 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | 사용 가능한 미러 소스를 나열합니다 |
| [x mirror yum current](#x-mirror-yum-current) | 현재 미러 소스의 URL 가져오기 |
| [x mirror yum set](#x-mirror-yum-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다 |
| [x mirror yum unset](#x-mirror-yum-unset) | 소스를 원래 공식 소스로 되돌립니다 |


### x mirror yum ls

사용 가능한 미러 소스를 나열합니다


- **사용법**:

```sh
x mirror yum ls
```

### x mirror yum current

현재 미러 소스의 URL 가져오기


- **사용법**:

```sh
x mirror yum current
```

### x mirror yum set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 다음 설정합니다


- **사용법**:

```sh
x mirror yum set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스의 이름 |


### x mirror yum unset

소스를 원래 공식 소스로 되돌립니다


- **사용법**:

```sh
x mirror yum unset
```