---
url: /ko/mod/apt/proxy.md
---
# x apt proxy

apt가 현재 사용하는 프록시 표시 또는 변경

## 예시

apt가 사용하는 프록시 설정

```sh
x apt proxy use http://127.0.0.1:8234
```

현재 셸에서만 유효한 임시 프록시 설정

```sh
x apt proxy try http://127.0.0.1:8234
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | apt가 사용하는 프록시 설정 |
| [x apt proxy unuse](#x-apt-proxy-unuse) | apt가 사용하는 프록시 해제 |
| [x apt proxy try](#x-apt-proxy-try) | 현재 셸에서만 유효한 프록시 설정 |
| [x apt proxy untry](#x-apt-proxy-untry) | 현재 셸에서만 유효한 프록시 해제 |
| [x apt proxy run](#x-apt-proxy-run) | 프록시 코드 실행 |


### x apt proxy use

apt가 사용하는 프록시 설정


- **사용법**:

```sh
x apt proxy use
```

### x apt proxy unuse

apt가 사용하는 프록시 해제


- **사용법**:

```sh
x apt proxy unuse
```

### x apt proxy try

현재 셸에서만 유효한 프록시 설정


- **사용법**:

```sh
x apt proxy try
```

### x apt proxy untry

현재 셸에서만 유효한 프록시 해제


- **사용법**:

```sh
x apt proxy untry
```

### x apt proxy run

프록시 코드 실행


- **사용법**:

```sh
x apt proxy run
```