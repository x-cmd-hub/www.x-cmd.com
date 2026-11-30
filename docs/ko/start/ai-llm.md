---
url: /ko/start/ai-llm.md
---

# AI/LLM 작업

x-cmd는 사용자의 업무 효율을 높이는 AI/LLM 역량을 가장 단순한 방식으로 도입하는 데 전념합니다.


## 로컬 모델과 클라우드 모델의 상호 보완, 각각의 강점

1. 여러 LLM 서비스 CLI를 일관된 방식으로 감쌌습니다. 사용자는 `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o`(ollama)를 현재 shell 환경(변수, 파일)과 조합해 LLM과 끊김 없이 대화할 수 있습니다.
2. 로컬 LLM은 프라이버시를 지키고 클라우드 LLM을 보완할 수 있다고 봅니다. 우리의 해법은 로컬 LLM과 클라우드 LLM의 끊김 없는 상호작용을 기반으로 하며, 각각의 강점을 드러냅니다.
3. 로컬 모델 서비스에서는 [ollama](https://ollama.ai)를 지원하는 데 집중합니다. 실제 사용 경험을 바탕으로 `ls`(로컬에 내려받은 모델 보기), `la`(사용 가능한 모델 목록 보기), `run`, `pull`을 강화했습니다. 추가로 ollama api를 바탕으로 openai, gemini, mistral, moonshot 모듈과 일관된 인터페이스도 감싸서 구현했습니다.


다음은 gemini, ollama, gpt-4o와 대화해 작업을 완료하는 예입니다.

## AI 애플리케이션 모듈

명령줄에서 LLM을 쓰는 경험을 개선하는 데 집중합니다. LLM의 도움(jiāchí)으로 사용자가 작업을 더 효율적으로 마칠 수 있도록 돕습니다:

1. [co 모듈 -- copilot](https://x-cmd.com/mod/co): x-cmd는 LLM으로 강화할 수 있는 모든 전통 명령어를 강화합니다. LLM의 환각을 줄이기 위해 프롬프트를 추가하며, 최종 목표는 llama 3 8B 같은 모델이 대부분의 시나리오에서 사용자 자연어에 맞는 명령어를 정확히 생성하도록 하는 것입니다.
2. 모든 명령줄 결과는 채팅 인터페이스를 구현한 LLM CLI로 파이프할 수 있습니다 -- @o([ollama](/ko/mod/ollama.md)), @gpt([openai](/ko/mod/openai.md), gpt3.5), @gpt4([openai](/ko/mod/openai.md) gpt4), @gemini([gemini](/ko/mod/gemini.md)) -- 사용자 프롬프트로 텍스트를 생성하거나 대화를 시작해 결과를 함께 살펴볼 수 있습니다.
3. x-cmd는 LLM 역량을 충분히 활용해 번역(tran), 집필([writer](/ko/mod/writer.md)), 로컬 이미지→텍스트(llava), 로컬 음성→텍스트([whisper](/ko/mod/whisper.md)) 같은 LLM 애플리케이션 모듈을 제공합니다.

개발 중입니다. 계속 지켜봐 주세요:

1. 도메인별로 맞춤 구성이 가능합니다. x-cmd의 shell이 결합(niánhé)과 확장이 쉬운 덕분에, x-cmd 모듈 메커니즘과 LLM Agent 기술로 전통 명령어의 기능을 확장해 나갈 것입니다.
2. x-cmd는 500개가 넘는 오픈소스 pkg를 활용해 LLM에 더 많은 행동력(xíngdònglì)을 불어넣겠습니다.


다음은 co와 tran을 써 본 시도입니다.


## 관련 [AI/LLM 모듈](/ko/mod/llmf.md)

- API 클라이언트:
  - [openai](/ko/mod/openai.md): OpenAI 웹서비스 클라이언트
  - [gemini](/ko/mod/gemini.md): Gemini 웹서비스 클라이언트
  - [mistral](/ko/mod/mistral.md): Mistral 웹서비스 클라이언트
  - [moonshot](/ko/mod/moonshot.md): Moonshot 웹서비스 클라이언트
  - [jina](/ko/mod/jina.md): Jina 웹서비스 클라이언트

- 로컬 모델과 애플리케이션 모듈:
  - [ollama](/ko/mod/ollama.md): Ollama CLI 강화(ls, la, run, pull 대화형 개선)와 웹서비스 클라이언트
  - [llmf](/ko/mod/llmf.md): 이 모듈은 로컬 모델 관리와 llamacpp 기반 api 웹서비스 클라이언트를 제공합니다
  - llava
  - [whisper](/ko/mod/whisper.md): 로컬 AI 음성 인식

- 애플리케이션:
  - tran: 여러 형식과 일괄 처리 환경에 적합한 번역 모듈 (TODO)
  - txt: 명령줄을 통한 텍스트 내용 관리
  - md: 문법 강조를 넣어 Markdown 문서를 더 보기 좋게 미리보기. (TODO)
  - chat: Chatgpt 명령줄 도구
  - coco: coco는 코드 관련 동작을 제공합니다. 우리 언어 모듈은 `,`와 `,,`를 지원합니다
  - co: copilot의 줄임말로, 로컬에서 실행 가능한 shell 명령어를 생성합니다. 가능하면 한 줄짜리로

## 관련 [AI/LLM 패키지](/ko/pkg/whispercpp.md)

- [how2](/ko/pkg/how2.md): how2는 Unix shell에서 작업을 수행하는 가장 간단한 방법을 찾는 도구입니다.
- [catai](/ko/pkg/catai.md): CatAI는 TypeScript로 개발한 명령줄 소프트웨어로, 사용자가 채팅 인터페이스를 통해 자기 컴퓨터에서 GGUF(Generalized Galerkin Unstructured Finite element) 모델을 실행할 수 있게 합니다.
- [whispercpp](/ko/pkg/whispercpp.md): whisper.cpp는 C/C++로 작성한 가벼운 지능형 음성 인식 라이브러리로, OpenAI의 Whisper 모델을 바탕으로 포팅한 것입니다. 딥러닝 모델로 음성을 텍스트로 바꾸는 기능을 목표로 합니다.
- llamafile:

## TODO

요즘 등장하는 AI 소프트웨어가 너무 많아 전부 pkg에 통합할 수는 없습니다. 우선 통합하지 않은 AI 도구들을 나열합니다. 사용자들이 참고하면 좋겠습니다:

- [LocalAI](https://localai.io/basics/getting_started/)
