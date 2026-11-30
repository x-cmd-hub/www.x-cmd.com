---
url: /ko/mod/umami/cfg.md
---
# x umami cfg

umami 모듈 설정 관리

## 사용법

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | 설정 항목 출력 |
| [x umami cfg set](#x-umami-cfg-set) | Umami 모듈 설정 |


### x umami cfg cat

설정 항목 출력


- **사용법**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Umami 모듈 설정


- **예시**:

액세스 토큰 설정

```sh
x umami cfg set token=<your-token>
```

토큰과 엔드포인트 설정

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

프로필을 지정하여 토큰 설정

```sh
x umami cfg set token=<token> --profile myprofile
```

현재 설정 보기

```sh
x umami cfg cat
```

- **사용법**:

```sh
x umami cfg|--cfg set <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
