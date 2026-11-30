---
url: /ko/mod/yum/proxy.md
---
# x yum proxy

yum이 현재 사용하는 프록시 표시 또는 변경

## 예시

yum이 사용할 프록시 설정

```sh
x yum proxy use http://127.0.0.1:8234
```

현재 셸에만 유효한 임시 프록시 설정

```sh
x yum proxy try http://127.0.0.1:8234
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | yum이 사용할 프록시 설정 |
| [x yum proxy unuse](#x-yum-proxy-unuse) | yum이 사용하는 프록시 해제 |
| [x yum proxy try](#x-yum-proxy-try) | 현재 셸에만 유효한 프록시 설정 |
| [x yum proxy untry](#x-yum-proxy-untry) | 현재 셸에만 유효한 프록시 해제 |
| [x yum proxy run](#x-yum-proxy-run) | 프록시 코드 실행 |


### x yum proxy use

yum이 사용할 프록시 설정


- **사용법**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

yum이 사용하는 프록시 해제


- **사용법**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

현재 셸에만 유효한 프록시 설정


- **사용법**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

현재 셸에만 유효한 프록시 해제


- **사용법**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

프록시 코드 실행


- **사용법**:

```sh
x yum proxy|--xproxy run
```