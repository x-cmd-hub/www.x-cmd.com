---
url: /ko/mod/apk/proxy.md
---
# x apk proxy

apk가 현재 사용하는 프록시를 표시하거나 변경

## 예시

apk가 사용하는 프록시 설정

```sh
x apk proxy use http://127.0.0.1:8234
```

현재 Shell에서만 유효한 임시 프록시 설정 (use보다 우선순위 높음)

```sh
x apk proxy try http://127.0.0.1:8234
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | apk가 사용하는 프록시 설정 |
| [x apk proxy unuse](#x-apk-proxy-unuse) | apk가 사용하는 프록시 해제 |
| [x apk proxy try](#x-apk-proxy-try) | 현재 Shell에서만 유효한 프록시 설정 |
| [x apk proxy untry](#x-apk-proxy-untry) | 현재 Shell에서만 유효한 프록시 해제 |
| [x apk proxy run](#x-apk-proxy-run) | 프록시 코드 실행 |


### x apk proxy use

apk가 사용하는 프록시 설정


- **사용법**:

```sh
x apk proxy use
```

### x apk proxy unuse

apk가 사용하는 프록시 해제


- **사용법**:

```sh
x apk proxy unuse
```

### x apk proxy try

현재 Shell에서만 유효한 프록시 설정


- **사용법**:

```sh
x apk proxy try
```

### x apk proxy untry

현재 Shell에서만 유효한 프록시 해제


- **사용법**:

```sh
x apk proxy untry
```

### x apk proxy run

프록시 코드 실행


- **사용법**:

```sh
x apk proxy run
```