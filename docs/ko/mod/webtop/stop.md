---
url: /ko/mod/webtop/stop.md
---
# x webtop stop

webtop 컨테이너 중지

## 예시

이름이 x-webtop-40000인 컨테이너 중지

```sh
x webtop container stop x-webtop-40000
```

접미사 이름이 40000인 컨테이너 중지

```sh
x webtop container stop 40000
```

ID가 1c574bbf68f1인 컨테이너 중지

```sh
x webtop container stop --id 1c574bbf68f1
```

모든 webtop 컨테이너 중지

```sh
x webtop container stop --all
```

## 사용법

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | 모든 webtop 컨테이너 중지 |


### x webtop stop --all

모든 webtop 컨테이너 중지


- **사용법**:

```sh
x webtop stop --all|-a
```