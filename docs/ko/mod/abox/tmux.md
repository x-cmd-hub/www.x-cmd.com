---
url: /ko/mod/abox/tmux.md
---
# x abox tmux

tmux를 통해 컨테이너에 연결


::: tip 컨테이너 안에서 tmux 세션을 시작합니다. 오래 실행되는 대화형 작업에 적합합니다.
컨테이너 이름을 지정하지 않으면 기본값으로 "abox-0"이라는 이름의 컨테이너에 연결합니다.
:::


## 예시

tmux를 통해 기본 컨테이너에 연결

```sh
x abox tmux
```

tmux를 통해 mybox라는 이름의 컨테이너에 연결 (단축형)

```sh
x abox t mybox
```

tmux를 통해 mybox라는 이름의 컨테이너에 연결하고 claude라는 이름의 tmux 세션 시작

```sh
x abox t mybox:claude
```

## 사용법

```sh
x abox tmux|t <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 이름 (선택 사항, 기본값 abox-0) |
