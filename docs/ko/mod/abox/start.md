---
url: /ko/mod/abox/start.md
---
# x abox start

새 abox 컨테이너 시작


::: tip 컨테이너 이름을 지정하지 않으면 기본값으로 "abox-0"을(를) 사용합니다.
--pass 또는 --key를 사용할 때는 --port를 지정해야 합니다.
:::


## 예시

SSH 공개 키와 포트 매핑으로 컨테이너 시작

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

기본 컨테이너 제거

```sh
x abox rm
```

기본 컨테이너 시작 (SSH 없음)

```sh
x abox start
```

무작위 비밀번호로 컨테이너를 시작하고 SSH로 연결 (비밀번호는 시작 출력 참고)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

SSH 공개 키로 mybox라는 이름의 컨테이너를 시작하고 대응하는 개인 키로 연결

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

호스트 Docker를 공유하여 컨테이너 시작 (컨테이너 안에서 docker 명령을 바로 사용 가능)

```sh
x abox start --dind
```

## 사용법

```sh
x abox start [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--key` |  | SSH 공개 키 파일 경로 (--port 필요) |
| `--pass` |  | SSH 비밀번호 (--port 필요, "-"를 지정하면 무작위 비밀번호가 자동 생성됨) |
| `--port`, `-p` |  | SSH 포트 매핑 (호스트 포트) |
| `--name`, `-n` |  | 컨테이너 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--dind` | 호스트 Docker 소켓을 마운트하여 컨테이너 안에서 호스트 Docker를 사용할 수 있게 함 (x docker run --dind와 동일) |
