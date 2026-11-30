---
url: /ko/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell)은 지능적이고 사용자 친화적인 명령줄 셸입니다.

이 모듈은 주로 fish 에서 x-cmd 도구 모음을 호출할 수 있도록 지원하며, 공식 웹사이트( fishshell.com ) 검색, 설치 없이 사용 (TODO), LLM 으로 fish 명령 생성 등의 기능을 추가합니다.

## 예시

공식 웹사이트 fishshell.com 에서 alias 관련 콘텐츠를 검색하고 검색 결과를 표시하기

```sh
x fish : alias
```

$HOME/.config/fish/config.fish 파일을 수정하여 x-cmd 도구 모음을 fish 환경에 도입 ; 완료 후 사용자는 fish 에서 x-cmd 도구 모음(x 명령, c 명령, @gpt, 쉼표 명령 등)을 사용할 수 있습니다

```sh
x fish setup
```

## 사용법

```sh
x fish [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `fish` 하위 명령 또는 옵션을 확장합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | fish 환경에 x-cmd 를 주입하기 |
| [x fish ddgo](#x-fish-ddgo) | fishshell.com 웹사이트에서 관련 정보 검색하기 |


### x fish setup

fish 환경에 x-cmd 를 주입하기


- **사용법**:

```sh
x fish setup|--setup
```

### x fish ddgo

fishshell.com 웹사이트에서 관련 정보 검색하기


- **사용법**:

```sh
x fish ddgo|: <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 내용 |
