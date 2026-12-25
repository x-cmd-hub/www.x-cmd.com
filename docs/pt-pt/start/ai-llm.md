---
url: /pt-pt/start/ai-llm.md
---

# Trabalho com IA/LLM

O x-cmd compromete-se a introduzir capacidades de IA/LLM da forma mais simples possível, para aumentar a eficiência de trabalho do utilizador.


## Modelos locais e modelos em nuvem complementam-se, cada um mostrando os seus pontos fortes

1. Encapsulamos de forma consistente as CLIs de vários serviços de LLM. Os utilizadores podem usar `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o` (ollama) sem esforço, combinados com o ambiente de shell atual (variáveis, ficheiros), para conversar com o LLM.
2. Acreditamos que um LLM local pode proteger a privacidade e complementar o LLM em nuvem; a nossa solução assenta numa interação sem esforço entre o LLM local e o LLM em nuvem, cada um mostrando os seus pontos fortes.
3. Nos serviços de modelos locais, o foco é o suporte a [ollama](https://ollama.ai); com base na experiência real de uso, aprimorámos `ls` (ver os modelos descarregados localmente), `la` (ver a lista de modelos disponíveis), `run` e `pull`; além disso, com base na API do ollama, também implementamos interfaces consistentes com os módulos openai, gemini, mistral e moonshot.


Abaixo estão demonstrações de interação com gemini, ollama e gpt-4o para completar tarefas.

## Módulos de aplicação de IA

O foco é melhorar a experiência de uso de LLM na linha de comandos, ajudando os utilizadores a completar tarefas de forma mais eficiente com o reforço do LLM (jiāchí - potenciação):

1. [módulo co -- copilot](https://x-cmd.com/mod/co): o x-cmd aprimora todos os comandos tradicionais que podem ser reforçados por LLM. Vamos acrescentar prompts para reduzir as alucinações do LLM, com o objetivo final de fazer modelos como o llama 3 8B gerarem corretamente comandos a partir da linguagem natural do utilizador na maioria dos cenários.
2. Todos os resultados da linha de comandos podem ser enviados por pipe para CLIs de LLM que implementam a interface de chat — @o ([ollama](/pt-pt/mod/ollama.md)), @gpt ([openai](/pt-pt/mod/openai.md), gpt3.5), @gpt4 ([openai](/pt-pt/mod/openai.md) gpt4), @gemini ([gemini](/pt-pt/mod/gemini.md)) — seja para gerar texto a partir dos prompts do utilizador, seja para iniciar um chat e discutir os resultados.
3. O x-cmd vai aproveitar ao máximo as capacidades de LLM para oferecer módulos de aplicação como tradução (tran), escrita ([writer](/pt-pt/mod/writer.md)), imagem-para-texto local (llava) e áudio-para-texto local ([whisper](/pt-pt/mod/whisper.md)).

Em desenvolvimento, fica de olho:

1. Cada domínio pode ser personalizado. Como o shell do x-cmd é fácil de colar (niánhé) e de estender, vamos usar o mecanismo de módulos do x-cmd e a tecnologia de LLM Agent para estender as funções dos comandos tradicionais.
2. O x-cmd vai aproveitar os mais de 500 pkgs open source de que dispõe para injetar mais força de ação (xíngdònglì) no LLM.


Abaixo estão tentativas com co e tran.


## Módulos relacionados com [IA/LLM](/pt-pt/mod/llmf.md)

- Cliente de API:
  - [openai](/pt-pt/mod/openai.md): Cliente do serviço web da OpenAI
  - [gemini](/pt-pt/mod/gemini.md): Cliente do serviço web do Gemini
  - [mistral](/pt-pt/mod/mistral.md): Cliente do serviço web do Mistral
  - [moonshot](/pt-pt/mod/moonshot.md): Cliente do serviço web do Moonshot
  - [jina](/pt-pt/mod/jina.md): Cliente do serviço web da Jina

- Modelos locais e módulos de aplicação:
  - [ollama](/pt-pt/mod/ollama.md): Melhoramento da CLI do Ollama (melhorias interativas em ls, la, run e pull) e cliente do serviço web
  - [llmf](/pt-pt/mod/llmf.md): Este módulo oferece gestão de modelos locais e cliente de serviço web de API baseado no llamacpp
  - llava
  - [whisper](/pt-pt/mod/whisper.md): Reconhecimento de fala local com IA

- Aplicações:
  - tran: módulo de tradução adequado a vários formatos e a ambientes de processamento em lote (TODO)
  - txt: gestão de conteúdo textual pela linha de comandos
  - md: pré-visualização mais elegante de documentos Markdown com realce de sintaxe. (TODO)
  - chat: ferramenta de linha de comandos do Chatgpt
  - coco: coco oferece operações relacionadas a código; nossos módulos de linguagem oferecem suporte a `,` e `,,`
  - co: abreviatura de copilot, gera comandos de shell executáveis localmente, de preferência de uma linha só

## Pacotes relacionados de [IA/LLM](/pt-pt/pkg/whispercpp.md)

- [how2](/pt-pt/pkg/how2.md): how2 é uma ferramenta para encontrar o jeito mais simples de accomplishar uma tarefa no shell Unix.
- [catai](/pt-pt/pkg/catai.md): CatAI é um software de linha de comandos desenvolvido em TypeScript que permite executar modelos GGUF (Generalized Galerkin Unstructured Finite element) no próprio computador por uma interface de chat.
- [whispercpp](/pt-pt/pkg/whispercpp.md): o whisper.cpp é uma biblioteca leve de reconhecimento de fala inteligente escrita em C/C++, um port do modelo Whisper da OpenAI, projetada para obter a funcionalidade de áudio-para-texto por meio de modelos de deep learning.
- llamafile:

## TODO

Hoje aparecem software de IA em abundância e não conseguimos integrar todos eles ao pkg. Abaixo estão listadas primeiro as ferramentas de IA não integradas; os utilizadores também podem consultar:

- [LocalAI](https://localai.io/basics/getting_started/)
