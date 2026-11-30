---
url: /ko/mod/git/sp.md
---
# x git sp

주로 중국에서 Bitbucket, Codeberg, GitHub, GitLab 접근을 최적화하기 위한 것으로, 단축명 설정과 프록시 구성을 포함합니다

## 예시

github, gitlab, codeberg, bitbucket에 http, https, socks5 프록시를 localhost:9999 주소로 설정합니다;가장 흔한 사용 사례입니다

```sh
x git sp setup localhost:9999

```

현재 서비스 제공자의 설정 상태 표시

```sh
x git sp status

```

setup 의 내용 지우기

```sh
x git sp cleanup
```

HTTP/SSH를 사용하여 단축명과 프록시를 설정

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | 서비스 제공자 단축명을 초기화하고 프록시를 설정합니다 |
| [x git sp cleanup](#x-git-sp-cleanup) | setup 의 내용 지우기 |
| [x git sp status](#x-git-sp-status) | 현재 서비스 제공자의 설정 상태 표시 |


### x git sp setup

서비스 제공자 단축명을 초기화하고 프록시를 설정합니다


- **예시**:

github, gitlab, codeberg, bitbucket에 http, https, socks5 프록시를 localhost:9999 주소로 설정합니다;가장 흔한 사용 사례입니다

```sh
x git sp setup localhost:9999

```

HTTP/SSH를 사용하여 단축명과 프록시를 설정

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **사용법**:

```sh
x git sp setup [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--http` |  | http 프로토콜로 프록시를 설정합니다 |
| `--ssh` |  | SSH 프로토콜로 프록시를 설정합니다 |
| `--proxy` |  | http 및 SSH 프로토콜로 프록시를 설정합니다 |


### x git sp cleanup

setup 의 내용 지우기


- **사용법**:

```sh
x git sp cleanup
```

### x git sp status

현재 서비스 제공자의 설정 상태 표시


- **사용법**:

```sh
x git sp status
```