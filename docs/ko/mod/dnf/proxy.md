---
url: /ko/mod/dnf/proxy.md
---
# x dnf proxy

dnf가 현재 사용하는 프록시를 표시하거나 변경

## 예시

dnf가 사용하는 프록시 설정

```sh
x dnf proxy use http://127.0.0.1:8234
```

현재 셸에서만 유효한 임시 프록시 설정(use보다 우선순위 높음)

```sh
x dnf proxy try http://127.0.0.1:8234
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | dnf가 사용하는 프록시 설정 |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | dnf가 사용하는 프록시 설정을 해제 |
| [x dnf proxy try](#x-dnf-proxy-try) | 현재 셸에서만 유효한 프록시 설정 |
| [x dnf proxy untry](#x-dnf-proxy-untry) | 현재 셸에서만 유효한 프록시 설정을 해제 |
| [x dnf proxy run](#x-dnf-proxy-run) | 프록시 코드 실행 |


### x dnf proxy use

dnf가 사용하는 프록시 설정


- **사용법**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

dnf가 사용하는 프록시 설정을 해제


- **사용법**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

현재 셸에서만 유효한 프록시 설정


- **사용법**:

```sh
x dnf proxy try
```

### x dnf proxy untry

현재 셸에서만 유효한 프록시 설정을 해제


- **사용법**:

```sh
x dnf proxy untry
```

### x dnf proxy run

프록시 코드 실행


- **사용법**:

```sh
x dnf proxy run
```