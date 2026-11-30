---
url: /ko/mod/yum/mirror.md
---
# x yum mirror

Debian/Ubuntu용 yum 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | 사용 가능한 미러 목록 표시 |
| [x yum mirror current](#x-yum-mirror-current) | 현재 미러 URL 가져오기 |
| [x yum mirror set](#x-yum-mirror-set) | 미러 설정, 현재 미러 중 하나를 선택하여 적용 |
| [x yum mirror unset](#x-yum-mirror-unset) | 소스를 기본 공식 소스로 재설정 |


### x yum mirror ls

사용 가능한 미러 목록 표시


- **사용법**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

현재 미러 URL 가져오기


- **사용법**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

미러 설정, 현재 미러 중 하나를 선택하여 적용


- **사용법**:

```sh
x yum mirror|--xmirror set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 서버 이름 |


### x yum mirror unset

소스를 기본 공식 소스로 재설정


- **사용법**:

```sh
x yum mirror|--xmirror unset
```