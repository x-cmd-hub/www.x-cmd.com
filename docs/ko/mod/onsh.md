---
url: /ko/mod/onsh.md
---
# x onsh

xonsh는 Python으로 구동되는 셸로, 사용자가 명령줄에서 Python 명령과 셸 명령을 섞어 사용할 수 있게 합니다.

이 모듈은 주로 xonsh에서 x-cmd 도구 모음을 호출할 수 있도록 지원하며, 공식 웹사이트( xon.sh ) 검색, 설치 없이 사용, LLM을 이용한 xonsh 명령 생성 등의 기능을 추가합니다.


::: tip xonsh에서는 `@<name>`이(가) 어노테이션으로 해석되므로, 인수를 제공하지 않으면 (예: `@gemini`), xonsh는 함수가 데코레이트될 때까지 기다립니다.
사용자는 `;`를 입력하여 이 문제를 피할 수 있습니다. 예: `@gemini ;`
:::


## 예시

$HOME/.xonshrc 파일을 수정하여 x-cmd 도구 모음(x 명령, c 명령, @gpt, 쉼표 명령 등)을 xonsh 환경에 도입합니다.

```sh
x onsh setup
```

xon.sh 웹사이트에서 "alias" 관련 콘텐츠를 검색하고 결과를 대화형 표 형식으로 표시

```sh
x onsh : alias
```

xonsh를 시작합니다. 로컬에 xonsh가 아직 설치되지 않은 경우 x-cmd pkg 시스템을 통해 자동으로 설치하여 사용합니다 (이 과정에서 환경 변수나 의존성에 영향을 주지 않습니다).

```sh
x onsh
```

## 사용법

```sh
x onsh [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `xonsh` 하위 명령 또는 옵션을 확장합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | $HOME/.xonshrc 파일을 수정하여 xonsh 환경에 x-cmd 도구 모음을 도입합니다 |
| [x onsh ddgo](#x-onsh-ddgo) | xon.sh 웹사이트에서 지정된 내용을 검색 |


### x onsh setup

$HOME/.xonshrc 파일을 수정하여 xonsh 환경에 x-cmd 도구 모음을 도입합니다


- **사용법**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

xon.sh 웹사이트에서 지정된 내용을 검색


- **사용법**:

```sh
x onsh ddgo|: <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 내용 |
