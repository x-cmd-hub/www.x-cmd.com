---
url: /ko/mod/llmf.md
---
# x llmf

llamafile 기반으로 의존성이나 설정 없이 로컬 대규모 언어 모델을 실행합니다.



주요 기능:
- OpenAI 호환 인터페이스를 갖춘 로컬 API 서버 시작 (serve)
- 빠른 텍스트 생성을 위한 명령줄 모드 (cli)
- 여러 턴 대화를 지원하는 대화형 채팅 (chat)
- 다운로드/가져오기/내보내기/조회 지원 모델 관리 (model)
- 토큰 수를 분석하는 텍스트 토큰화 (tokenize)



지원 형식: GGUF, llamafile


::: tip 사용 팁:
1. 처음 사용할 때 'x llmf init'을 실행하여 대화형으로 설정합니다
2. 'x llmf serve --nobrowser'로 API 서비스를 시작합니다
3. 터미널에서 '@l' 단축키로 대화합니다
4. 모델은 ~/.x-cmd/data/llmf/model/ 에 저장됩니다
:::


## 예시

예시: 대화형 초기화

```sh
x llmf init
```

예시: API 서버 시작

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

예시: 명령줄에서 빠른 텍스트 생성

```sh
x llmf cli -p 'Write a Python function'
```

예시: 로컬 모델 나열

```sh
x llmf model ls
```

예시: 지정한 모델 다운로드

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# 소개



llmf(LLM file)는 자주 쓰는 대형 언어 모델을 내려받고 관리하는 도구로, 다음 목표를 가지고 있습니다:


- 대형 언어 모델 내려받고 관리하기
- llamafile을 사용해 LLM 실행하기(llama.cpp는 백엔드 서비스와 클라이언트 실행 모드를 모두 제공합니다)
- catai 같은 다른 로컬 언어 모델 러너에 모델 제공하기



할 일:


- 사용자의 로컬 그래픽 카드 하드웨어 상황에 맞춰 llama.cpp의 최적 버전 내려받기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x llmf serve](/ko/mod/llmf/serve.md) | OpenAI 호환 HTTP 인터페이스를 제공하는 API 서버 모드를 시작한다 |
| [x llmf cli](/ko/mod/llmf/cli.md) | 빠른 텍스트 생성을 위한 명령줄 인터페이스 모드 |
| [x llmf chat](/ko/mod/llmf/chat.md) | OpenAI 호환 API를 통한 여러 턴 대화를 위한 채팅 모드 |
| [x llmf model](/ko/mod/llmf/model.md) | 다운로드, 가져오기, 내보내기, 조회를 지원하는 로컬 모델 관리 |
| [x llmf tokenize](/ko/mod/llmf/tokenize.md) | 텍스트 토큰화, 토큰 수 및 세부 정보 분석 |
| [x llmf init](/ko/mod/llmf/init.md) | 기본 모델과 설정을 위한 대화형 초기화 마법사 |
| [x llmf --cfg](/ko/mod/llmf/--cfg.md) | 지속적인 설정을 위한 구성 관리 |
| [x llmf --cur](/ko/mod/llmf/--cur.md) | 현재 세션 기본값 관리 (임시 재정의) |
