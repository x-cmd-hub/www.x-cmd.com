---
url: /ko/mod/llmf/serve.md
---
# x llmf serve

OpenAI 호환 HTTP 인터페이스를 제공하는 API 서버 모드를 시작한다

## 예시

예시: API 서버 시작

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## 사용법

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | 모델 파일 경로 지정 (GGUF 형식) |
| `--mmproj` &lt;FPATH&gt; |  | 멀티모달 투영 모델 경로 지정 (LLaVA 비전 모델, GGUF 형식) |
| `-p`, `--port` &lt;PORT&gt; |  | 서버 수신 포트 설정 |
| `--host` &lt;IPADDR&gt; |  | 서버 수신 주소 설정 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--nobrowser` | 시작할 때 브라우저를 자동으로 열지 않음 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | 네이티브 llamafile 서버 인자 전달 |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | 텍스트 임베딩 생성, bge 모델 시리즈 필요 |


### x llmf serve --

네이티브 llamafile 서버 인자 전달


- **사용법**:

```sh
x llmf serve -- <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | llamafile --server 추가 인자 |


### x llmf serve getembedding

텍스트 임베딩 생성, bge 모델 시리즈 필요


- **사용법**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 임베딩을 생성할 텍스트 문자열 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | 파일에서 텍스트 내용 읽기 |
