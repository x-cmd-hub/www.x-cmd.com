---
url: /ko/mod/apt/mirror.md
---
# x apt mirror

Debian/Ubuntu용 apt 미러를 설정

## 예시

apt 미러 소스를 칭화대학교 미러(TUNA)로 설정

```sh
x apt mirror set tuna
```

사용 가능한 미러 소스 목록 표시

```sh
x apt mirror ls
```

미러 설정 복원

```sh
x apt mirror unset
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | 사용 가능한 미러 소스 나열 |
| [x apt mirror current](#x-apt-mirror-current) | 현재 미러 소스 url 가져오기 |
| [x apt mirror set](#x-apt-mirror-set) | 미러 소스 설정, 현재 미러 소스 중 하나를 선택한 후 설정합니다 |
| [x apt mirror unset](#x-apt-mirror-unset) | 미러 구성 복원 |


### x apt mirror ls

사용 가능한 미러 소스 나열


- **사용법**:

```sh
x apt mirror ls
```

### x apt mirror current

현재 미러 소스 url 가져오기


- **사용법**:

```sh
x apt mirror current
```

### x apt mirror set

미러 소스 설정, 현재 미러 소스 중 하나를 선택한 후 설정합니다


- **사용법**:

```sh
x apt mirror set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 미러 소스 이름 |


### x apt mirror unset

미러 구성 복원


- **사용법**:

```sh
x apt mirror unset
```