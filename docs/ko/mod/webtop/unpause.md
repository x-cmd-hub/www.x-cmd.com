---
url: /ko/mod/webtop/unpause.md
---
# x webtop unpause

webtop 컨테이너 내의 프로세스 재개

## 예시

x-webtop-40000 컨테이너 내의 모든 프로세스 재개

```sh
x webtop container unpause x-webtop-40000
```

ID가 1c574bbf68f1인 컨테이너 내부의 프로세스 재개

```sh
x webtop container unpause --id 1c574bbf68f1
```

webtop 컨테이너들 내의 모든 프로세스 재개

```sh
x webtop container unpause --all
```

## 사용법

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | 컨테이너 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | 모든 webtop 컨테이너 |


### x webtop unpause --all

모든 webtop 컨테이너


- **사용법**:

```sh
x webtop unpause --all|-a
```