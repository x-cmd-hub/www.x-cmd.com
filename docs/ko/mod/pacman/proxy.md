---
url: /ko/mod/pacman/proxy.md
---
# x pacman proxy

pacman이 현재 사용하는 프록시를 표시하거나 변경

## 예시

pacman이 사용하는 프록시 설정

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

현재 셸에서만 유효한 임시 프록시 설정

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | pacman이 사용하는 프록시 설정 |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | pacman이 사용하는 프록시 설정 해제 |
| [x pacman proxy try](#x-pacman-proxy-try) | 현재 셸에서만 유효한 프록시 설정 |
| [x pacman proxy untry](#x-pacman-proxy-untry) | 현재 셸에서만 유효한 프록시 설정 해제 |
| [x pacman proxy run](#x-pacman-proxy-run) | 프록시 코드 실행 |


### x pacman proxy use

pacman이 사용하는 프록시 설정


- **사용법**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

pacman이 사용하는 프록시 설정 해제


- **사용법**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

현재 셸에서만 유효한 프록시 설정


- **사용법**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

현재 셸에서만 유효한 프록시 설정 해제


- **사용법**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

프록시 코드 실행


- **사용법**:

```sh
x pacman proxy|--xproxy run
```