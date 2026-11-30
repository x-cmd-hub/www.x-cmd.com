---
url: /ko/mod/cht.md
---
# x cht

내용은 cheat.sh에서 가져옵니다. 도움말 문서와 비교하면 이 모듈은 간결하면서도 방대한 사용 예제를 제공하여 쉽게 찾을 수 있으며, 치트시트와 같습니다.

## 예시

예시: ls 명령어 치트시트 가져오기

```sh
x cht ls
```

예시: Python 언어 치트시트 가져오기

```sh
x cht python
```

예시: Python의 hello 관련 예제 가져오기

```sh
x cht python/hello
```

예시: 'python'을 포함한 치트시트 검색

```sh
x cht -s python
```

예시: 모든 치트시트에서 'python'을 재귀적으로 검색

```sh
x cht -s -r python
```

예시: 대소문자를 구분하지 않고 'PYTHON' 검색

```sh
x cht -s -i PYTHON
```

예시: '.py'을 단어 경계로 검색

```sh
x cht -s -b .py
```

예시: 초보자 친화적인 Python 치트시트 가져오기

```sh
x cht --learn python
```

예시: Python 한 줄 팁 모음 가져오기

```sh
x cht 1line python
```

예시: Python의 특이한 예시 모음 가져오기

```sh
x cht weirdness python
```

예시: 사용 가능한 모든 치트시트 나열

```sh
x cht -l
```

예시: cheat.sh 소개 및 사용 가이드 표시

```sh
x cht -i
```

## 사용법

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 명령어 이름, 프로그래밍 언어, 치트시트(예: python/hello) |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | 프로그래밍 언어용 한 줄 코드 모음 |
| `--weirdness` |  | 프로그래밍 언어의 특이한 예시 모음 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-h`, `--help` | cht 모듈 사용 도움말 표시 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cht :intro](/ko/mod/cht/:intro.md) | cheat.sh 소개, 가장 중요한 사용법 질문을 다룹니다 |
| [x cht :list](/ko/mod/cht/:list.md) | 모든 치트시트 나열 |
| [x cht --search](/ko/mod/cht/--search.md) | 키워드로 검색 |
| [x cht :learn](/ko/mod/cht/:learn.md) | 해당 언어를 배우기 시작하기에 완벽한 learn-x-in-minutes 언어 치트시트를 표시합니다 |
| [x cht :h](/ko/mod/cht/:h.md) | cheat.sh 사용자 설명서 가져오기 |
