---
url: /ko/mod/llmf/cli.md
---
# x llmf cli

빠른 텍스트 생성을 위한 명령줄 인터페이스 모드

## 예시

예시: 명령줄에서 빠른 텍스트 생성

```sh
x llmf cli -p 'Write a story about llamafile'
```

## 사용법

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | 모델 파일 경로 지정 (GGUF 형식) |
| `--mmproj` &lt;FPATH&gt; |  | 멀티모달 투영 모델 경로 지정 (LLaVA 비전 모델) |
| `-p`, `--prompt` &lt;STRING&gt; |  | 텍스트 생성을 위한 프롬프트 설정 |
| `-t`, `--temp` &lt;N&gt; |  | 생성 온도(무작위성 수준) 설정 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--stdin` | stdin에서 내용을 읽어 프롬프트에 덧붙임 |
| `-`, `--edit` | 대화형 편집기로 프롬프트 편집 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | 네이티브 llamafile CLI 인자 전달 |


### x llmf cli --

네이티브 llamafile CLI 인자 전달


- **사용법**:

```sh
x llmf cli -- <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | llamafile --cli 추가 인자 |
