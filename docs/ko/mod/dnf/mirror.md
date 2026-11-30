---
url: /ko/mod/dnf/mirror.md
---
# x dnf mirror

debian/ubuntu 용 dnf 미러 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | 사용 가능한 미러 소스를 나열한다 |
| [x dnf mirror current](#x-dnf-mirror-current) | 현재 미러 소스의 URL을 가져온다 |
| [x dnf mirror set](#x-dnf-mirror-set) | 미러 소스를 설정한다: 현재 미러 소스에서 하나를 선택해 적용한다 |
| [x dnf mirror unset](#x-dnf-mirror-unset) | 소스를 원래 공식 소스로 되돌린다 |


### x dnf mirror ls

사용 가능한 미러 소스를 나열한다


- **사용법**:

```sh
x dnf mirror ls
```

### x dnf mirror current

현재 미러 소스의 URL을 가져온다


- **사용법**:

```sh
x dnf mirror current
```

### x dnf mirror set

미러 소스를 설정한다: 현재 미러 소스에서 하나를 선택해 적용한다


- **사용법**:

```sh
x dnf mirror set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스 이름 |


### x dnf mirror unset

소스를 원래 공식 소스로 되돌린다


- **사용법**:

```sh
x dnf mirror unset
```