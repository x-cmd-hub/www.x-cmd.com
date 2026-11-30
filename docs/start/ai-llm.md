---
url: /start/ai-llm.md
---

# AI/LLM Work

x-cmd is committed to introducing AI/LLM capabilities in the simplest way to enhance user work efficiency.


## Local Models and Cloud Models Complement Each Other, Each Showing Their Strengths

1. We have encapsulated various LLM service CLIs in a consistent way. Users can seamlessly use `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o` (ollama), combined with current shell environment (variables, files), to dialogue with LLM.
2. We believe that local LLM can protect privacy and complement cloud LLM; our solution is built with seamless interaction between local LLM and cloud LLM, each showing their strengths.
3. On local model services, we focus on supporting [ollama](https://ollama.ai); based on actual usage experience, we have enhanced `ls` (view downloaded models locally), `la` (view available model list), `run`, `pull`; additionally based on ollama api, we have also implemented interfaces consistent with openai, gemini, mistral, moonshot modules as encapsulation.


Here are demonstrations of interacting with gemini, ollama, and gpt-4o to complete tasks.

## AI Application Modules

We focus on improving LLM experience in command line usage, assisting users to complete tasks more efficiently with LLM加持 (jiāchí - empowerment):

1. [co module -- copilot](https://x-cmd.com/mod/co): x-cmd will enhance all traditional commands that can be LLM-enhanced. We will add prompts to reduce LLM hallucinations, with the ultimate goal of enabling models like llama 3 8B to correctly generate commands based on user natural language in most scenarios.
2. All command line results can be piped to LLM CLIs implementing the chat interface -- @o ([ollama](/mod/ollama.md)), @gpt ([openai](/mod/openai.md), gpt3.5), @gpt4 ([openai](/mod/openai.md) gpt4), @gemini ([gemini](/mod/gemini.md)) -- either generating text based on user prompts or starting chat to discuss results.
3. x-cmd will fully leverage LLM capabilities to provide LLM application modules such as translation (tran), writing ([writer](/mod/writer.md)), local image-to-text (llava), and local audio-to-text ([whisper](/mod/whisper.md)).

Under development, stay tuned:

1. Each domain can be tailored. Thanks to x-cmd's shell being easy to粘合 (niánhé) and extend, we will use x-cmd module mechanism and LLM Agent technology to extend traditional command functions.
2. x-cmd will leverage its 500+ open-source pkgs to inject more行动力 (xíngdònglì) into LLM.


Here are attempts with co and tran.


## Related [AI/LLM Modules](/mod/llmf.md)

- API Client:
  - [openai](/mod/openai.md): OpenAI Webservice Client
  - [gemini](/mod/gemini.md): Gemini Webservice Client
  - [mistral](/mod/mistral.md): Mistral Webservice Client
  - [moonshot](/mod/moonshot.md): Moonshot Webservice Client
  - [jina](/mod/jina.md): Jina Webservice Client

- Local Models and Application Modules:
  - [ollama](/mod/ollama.md): Ollama CLI Enhancement (ls, la, run, pull interactive enhancements) and Webservice Client
  - [llmf](/mod/llmf.md): This module provides local model management and llamacpp-based api webservice client
  - llava
  - [whisper](/mod/whisper.md): Local AI Speech Recognition

- Applications:
  - tran: Translation module suitable for multiple formats and batch processing environments (TODO)
  - txt: Text content management via command line
  - md: More elegantly preview Markdown documents through syntax highlighting. (TODO)
  - chat: Chatgpt command line tool
  - coco: coco provides code-related operations; our language modules provide `,` and `,,` support
  - co: abbreviation for copilot, generates shell commands executable locally, preferably one-liners

## Related [AI/LLM Packages](/pkg/whispercpp.md)

- [how2](/pkg/how2.md): how2 is a tool to find the simplest way to accomplish a task in the Unix shell.
- [catai](/pkg/catai.md): CatAI is a TypeScript-developed command line software that allows users to run GGUF (Generalized Galerkin Unstructured Finite element) models on their computers through a chat interface.
- [whispercpp](/pkg/whispercpp.md): whisper.cpp is a lightweight intelligent speech recognition library written in C/C++, a port based on OpenAI's Whisper model, designed to achieve audio-to-text functionality through deep learning models.
- llamafile:

## TODO

There are currently too many AI software appearing, and we cannot integrate all of them into pkg. Here are unintegrated AI tools listed first, users can also refer to:

- [LocalAI](https://localai.io/basics/getting_started/)
