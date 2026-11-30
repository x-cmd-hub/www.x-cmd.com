---
url: /ko/mod/webtop/pause.md
---
# x webtop pause

webtop 컨테이너 내의 모든 프로세스 일시 중지

## 예시

x-webtop-40000 컨테이너 내의 모든 프로세스 일시 중지

```sh
x webtop container pause x-webtop-40000
```

ID가 1c574bbf68f1인 컨테이너 내부의 프로세스 일시 중지

```sh
x webtop container pause --id 1c574bbf68f1
```

webtop 컨테이너들 내의 모든 프로세스 일시 중지

```sh
x webtop container pause --all
```

## 사용법

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 컨테이너 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | 모든 webtop 컨테이너 |


### x webtop pause --all

모든 webtop 컨테이너


- **사용법**:

```sh
x webtop pause --all|-a
```