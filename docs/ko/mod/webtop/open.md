---
url: /ko/mod/webtop/open.md
---
# x webtop open

브라우저에서 webtop 컨테이너의 데스크톱을 열거나 관련 리소스 웹사이트를 방문하세요

## 예시

대화형 UI를 사용하여 사용 가능한 webtop 컨테이너를 선택하고 브라우저에서 엽니다

```sh
x webtop open
```

브라우저로 x-webtop-40000 컨테이너의 데스크톱 열기

```sh
x webtop open x-webtop-40000
```

공식 Webtop GitHub 열기

```sh
x webtop open github
```

공식 Webtop 웹사이트 열기

```sh
x webtop open default
```

## 사용법

```sh
x webtop open|o [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop open gh](#x-webtop-open-gh) | 공식 Webtop GitHub 열기 |
| [x webtop open default](#x-webtop-open-default) | 공식 Webtop 웹사이트 열기 |


### x webtop open gh

공식 Webtop GitHub 열기


- **사용법**:

```sh
x webtop open|o gh|github
```

### x webtop open default

공식 Webtop 웹사이트 열기


- **사용법**:

```sh
x webtop open|o default
```