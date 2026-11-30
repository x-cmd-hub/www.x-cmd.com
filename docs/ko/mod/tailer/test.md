---
url: /ko/mod/tailer/test.md
---
# x tailer test

tailer의 처리량 및 지연 시간 성능을 테스트합니다

## 예시

예: 기본 10000개 메시지 테스트

```sh
x tailer test
```

예: 50000개 메시지를 테스트합니다

```sh
x tailer test --count 50000
```

예: GC 임계값을 20000개 메시지로 설정합니다

```sh
x tailer test --gc 20000
```

예: 500개 메시지로 배치 쓰기 크기를 설정합니다

```sh
x tailer test --batch-size 500
```

예: 테스트 디렉터리로 /tmp/tailer_test를 사용합니다

```sh
x tailer test --dir /tmp/tailer_test
```

예: Docker 컨테이너에서 전송기 실행

```sh
x tailer test --docker
```

예: bash:3 이미지로 테스트합니다

```sh
x tailer test --docker --docker-image bash:3
```

예: bash:3 이미지와 bash 셸로 테스트합니다

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## 사용법

```sh
x tailer test [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--count` |  | 보낼 메시지 수, 기본값 10000 |
| `--dir` |  | 테스트 디렉터리 경로, 기본값 ./.tmp |
| `--batch-size` |  | 지연 파일 기록 시 배치 크기, 기본값 1000 |
| `--gc` |  | 큐 GC 임계값, 이 개수의 메시지를 처리한 후 큐 파일을 교체합니다. 기본값 10000 |
| `--docker-image` |  | Docker 이미지 이름, 기본값 ubuntu |
| `--docker-shell` |  | Docker 컨테이너에서 사용할 셸, 기본값 bash |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--docker` | Docker 컨테이너에서 전송기 실행 |
