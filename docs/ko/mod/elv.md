---
url: /ko/mod/elv.md
---
# x elv

elvish 는 Go로 작성된 새로운 셸로, 명령줄에서 복잡한 데이터 조작과 상호작용을 수행하려는 사용자에게 적합합니다.

이 모듈은 주로 elvish 에서 x-cmd 도구 세트를 호출할 수 있도록 지원하며, 공식 웹사이트( elv.sh ) 검색, 설치 없이 사용, LLM 을 통한 elvish 명령 생성 등의 기능을 추가합니다.

## 예시

elvish 환경에 x-cmd 도구 세트(x 명령, c 명령, @gpt, 쉼표 명령 등)를 도입합니다.

```sh
x elv --setup
```

elv.sh 웹사이트에서 "alias" 관련 콘텐츠를 검색하고 검색 결과를 대화형 테이블 형식으로 표시한다.

```sh
x elv : alias
```

elvish 를 시작합니다. 로컬에 elvish 가 아직 설치되지 않은 경우 x-cmd pkg 시스템을 통해 자동으로 설치하여 사용합니다 (이 과정은 환경 변수나 의존성에 영향을 주지 않습니다).

```sh
x elv
```

## 사용법

```sh
x elv [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `elvish` 하위 명령이나 옵션을 확장한다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | elvish 환경에 x-cmd 도구 세트를 도입합니다. 기본값은 all 입니다. |
| [x elv ddgo](#x-elv-ddgo) | elv.sh 웹사이트에서 지정된 내용을 검색한다 |


### x elv setup

elvish 환경에 x-cmd 도구 세트를 도입합니다. 기본값은 all 입니다.


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (기본) 한 번의 클릭으로 x-cmd 도구 세트를 elvish 환경에 도입합니다 (lib 디렉터리의 a.elv 와 x.elv 파일을 도입)하고 $HOME/.config/elvish/rc.elv 파일을 수정하여 x-cmd 도구 세트를 도입합니다. |
| [x elv setup mod](#x-elv-setup-mod) | x-cmd 의 확장 모듈만 elvish 환경에 도입합니다 (lib 디렉터리의 a.elv 와 x.elv 파일을 도입). 하지만 rc.elv 에는 자동으로 도입하지 않습니다 (lib 디렉터리의 a.elv 와 x.elv 파일만 도입). |
| [x elv setup rc](#x-elv-setup-rc) | x-cmd 도구 세트를 도입하기 위해서만 $HOME/.config/elvish/rc.elv 파일을 수정합니다 (lib 디렉터리의 a.elv 와 x.elv 두 파일은 자동으로 도입되지 않습니다). |


### x elv setup all

(기본) 한 번의 클릭으로 x-cmd 도구 세트를 elvish 환경에 도입합니다 (lib 디렉터리의 a.elv 와 x.elv 파일을 도입)하고 $HOME/.config/elvish/rc.elv 파일을 수정하여 x-cmd 도구 세트를 도입합니다.


- **사용법**:

```sh
x elv setup|--setup all
```

### x elv setup mod

x-cmd 의 확장 모듈만 elvish 환경에 도입합니다 (lib 디렉터리의 a.elv 와 x.elv 파일을 도입). 하지만 rc.elv 에는 자동으로 도입하지 않습니다 (lib 디렉터리의 a.elv 와 x.elv 파일만 도입).


- **사용법**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

x-cmd 도구 세트를 도입하기 위해서만 $HOME/.config/elvish/rc.elv 파일을 수정합니다 (lib 디렉터리의 a.elv 와 x.elv 두 파일은 자동으로 도입되지 않습니다).


- **사용법**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

elv.sh 웹사이트에서 지정된 내용을 검색한다


- **사용법**:

```sh
x elv ddgo|: <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 콘텐츠 |
