---
url: /ko/mod/ollama.md
---
# x ollama

Ollama를 위한 명령줄 클라이언트 도구로, 대규모 언어 모델을 로컬에서 실행하기 위한 오픈소스 프레임워크입니다.

## 예시

원격 모델을 보고 다운로드하기 위한 대화형 UI

```sh
x ollama la
```

로컬에 다운로드된 모델 보기

```sh
x ollama ls
```

파일 내용을 중국어로 번역하기(별칭 사용)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

CentOS에 대한 위키백과 내용을 바탕으로 대화

```sh
x wkp extract CentOS | @o
```

파일의 내용을 중국어로 번역

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

ollama 설치

```sh
x ollama install
```

mistral 모델 다운로드

```sh
x ollama pull mistral
```
## 소개

x ollama 모듈은 Ollama, 즉 로컬에 대형 언어 모델을 배포하기 위한 오픈소스 프레임워크의 명령줄 클라이언트 도구로, x-cmd가 구동하고 Posix Shell, AWK, Curl을 주로 사용해 구현했습니다.

## 사용법

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--help`, `-h` | ollama 도움말 |
| `--version`, `-v` | 버전 정보 표시 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ollama init](/ko/mod/ollama/init.md) | 대화형 모드로 구성을 초기화합니다 |
| [x ollama --cfg](/ko/mod/ollama/--cfg.md) | 모델 구성을 관리합니다 |
| [x ollama chat](/ko/mod/ollama/chat.md) | 모델과 대화합니다 |
| [x ollama install](/ko/mod/ollama/install.md) | ollama 설치 |
| [x ollama uninstall](/ko/mod/ollama/uninstall.md) | ollama 제거 |
| [x ollama serve](/ko/mod/ollama/serve.md) | ollama 시작 |
| [x ollama create](/ko/mod/ollama/create.md) | Modelfile에서 모델 만들기 |
| [x ollama la](/ko/mod/ollama/la.md) | 원격 모델을 보고 관리하기 위한 대화형 UI |
| [x ollama show](/ko/mod/ollama/show.md) | 모델 정보 표시 |
| [x ollama run](/ko/mod/ollama/run.md) | 모델 실행 |
| [x ollama pull](/ko/mod/ollama/pull.md) | 레지스트리에서 모델 가져오기 |
| [x ollama push](/ko/mod/ollama/push.md) | 레지스트리에 모델 푸시 |
| [x ollama help](/ko/mod/ollama/help.md) | 모든 명령에 대한 도움말 |
| [x ollama ls](/ko/mod/ollama/ls.md) | 로컬에 다운로드된 모델 보기 |
| [x ollama cp](/ko/mod/ollama/cp.md) | 모델 복사 |
| [x ollama rm](/ko/mod/ollama/rm.md) | 모델 제거 |
