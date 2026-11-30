---
url: /ko/mod/jina.md
---
# x jina

jina.ai용 CLI로, 웹사이트 콘텐츠 가져오기, 벡터 데이터 생성 등의 기능을 제공합니다.


::: tip
- Jina API 키 받기: https://jina.ai/embeddings/#apiform
- 대화형 환경에서 `x jina init` 로 설정을 초기화합니다. 설정은 로컬에 저장됩니다.
- `x jina --cfg apikey=<apikey>` 명령을 실행하여 API 키를 추가합니다.
:::


## 예시

x-cmd 웹사이트의 내용을 가져와 Markdown 형식으로 반환합니다. 'x jina reader https://x-cmd.com'의 축약형입니다

```sh
x jina https://x-cmd.com
```

x-cmd 웹사이트의 내용을 가져와 HTML 형식으로 반환합니다

```sh
x jina reader --html https://x-cmd.com
```

모든 임베딩 모델을 나열합니다

```sh
x jina embed model ls
```

'how are you' 문자열의 벡터 데이터를 생성합니다

```sh
x jina embed generate how are you
```

'license file' 문자열의 벡터 데이터를 생성합니다

```sh
x jina embed generate --file ./license
```

스트리밍으로 "how are you" 문자열의 벡터 데이터를 생성합니다

```sh
echo how are you | x jina embed generate -
```

'\n' 구분자로 LICENSE 파일을 분할하고 'how are you'의 벡터 표현과 가장 유사한 상위 3개 문장을 찾습니다

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

file a와 file b 중 어느 파일이 'how are you'의 내용과 가장 유사한지 확인합니다

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

모든 리랭커 모델을 나열합니다

```sh
x jina reranker model ls
```
## 소개

jina.ai 회사의 인터페이스를 기반으로 Jina 모듈은 주로 다음 기능을 제공합니다:


- Web Reader
- Text Embedding
- Information rerank



## 주요 기능

Jina 모듈의 Reader 기능을 통해 대형 AI 모델이 웹사이트 내용을 편리하고 실시간으로 가져올 수 있는 능력을 갖게 됩니다.

llmf와 ollama 같은 로컬 모델이든, ChatGPT, Kimi, Gemini 같은 클라우드 기반 모델이든, 모두 웹사이트 내용을 가져와 실시간으로 처리할 수 있습니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x jina init](/ko/mod/jina/init.md) | 대화형 모드로 설정을 초기화합니다 |
| [x jina --cfg](/ko/mod/jina/--cfg.md) | apikey 등 설정 항목을 관리합니다 |
| [x jina embedding](/ko/mod/jina/embedding.md) | 벡터로 텍스트의 의미를 표현합니다 |
| [x jina reranker](/ko/mod/jina/reranker.md) | 리랭커 데이터를 생성합니다 |
| [x jina reader](/ko/mod/jina/reader.md) | 웹사이트 데이터를 가져옵니다 |
| [x jina search](/ko/mod/jina/search.md) | 웹에서 질의를 검색하고 상위 5개 결과를 반환합니다 |
