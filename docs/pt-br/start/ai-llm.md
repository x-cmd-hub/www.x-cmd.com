---
url: /pt-br/start/ai-llm.md
---

# Trabalho com IA/LLM

O x-cmd se compromete a introduzir capacidades de IA/LLM da forma mais simples possível, para aumentar a eficiência de trabalho do usuário.


## Modelos locais e modelos em nuvem se complementam, cada um mostrando suas forças

1. Encapsulamos de forma consistente as CLIs de vários serviços de LLM. Os usuários podem usar `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o` (ollama) sem atrito, combinado com o ambiente de shell atual (variáveis, arquivos), para conversar com o LLM.
2. Acreditamos que um LLM local pode proteger a privacidade e complementar o LLM em nuvem; nossa solução é construída sobre uma interação sem atrito entre o LLM local e o LLM em nuvem, cada um mostrando suas forças.
3. Nos serviços de modelos locais, o foco é o suporte a [ollama](https://ollama.ai); com base na experiência real de uso, aprimoramos `ls` (ver os modelos baixados localmente), `la` (ver a lista de modelos disponíveis), `run` e `pull`; além disso, com base na API do ollama, também implementamos interfaces consistentes com os módulos openai, gemini, mistral e moonshot.


Abaixo estão demonstrações de interação com gemini, ollama e gpt-4o para completar tarefas.

## Módulos de aplicação de IA

O foco é melhorar a experiência de uso de LLM na linha de comando, ajudando os usuários a completar tarefas de forma mais eficiente com o reforço do LLM (jiāchí - empowerment):

1. [módulo co -- copilot](https://x-cmd.com/mod/co): o x-cmd aprimora todos os comandos tradicionais que podem ser reforçados por LLM. Vamos acrescentar prompts para reduzir as alucinações do LLM, com o objetivo final de fazer modelos como o llama 3 8B gerarem corretamente comandos a partir da linguagem natural do usuário na maioria dos cenários.
2. Todos os resultados da linha de comando podem ser enviados por pipe para CLIs de LLM que implementam a interface de chat -- @o ([ollama](/pt-br/mod/ollama.md)), @gpt ([openai](/pt-br/mod/openai.md), gpt3.5), @gpt4 ([openai](/pt-br/mod/openai.md) gpt4), @gemini ([gemini](/pt-br/mod/gemini.md)) -- seja para gerar texto a partir dos prompts do usuário, seja para iniciar um chat e discutir os resultados.
3. O x-cmd vai aproveitar ao máximo as capacidades de LLM para oferecer módulos de aplicação como tradução (tran), escrita ([writer](/pt-br/mod/writer.md)), imagem-para-texto local (llava) e áudio-para-texto local ([whisper](/pt-br/mod/whisper.md)).

Em desenvolvimento, fique de olho:

1. Cada domínio pode ser customizado. Como o shell do x-cmd é fácil de colar (niánhé) e de estender, vamos usar o mecanismo de módulos do x-cmd e a tecnologia de LLM Agent para estender as funções dos comandos tradicionais.
2. O x-cmd vai aproveitar seus mais de 500 pkgs open source para injetar mais força de ação (xíngdònglì) no LLM.


Abaixo estão tentativas com co e tran.


## Módulos relacionados de [IA/LLM](/pt-br/mod/llmf.md)

- Cliente de API:
  - [openai](/pt-br/mod/openai.md): Cliente do serviço web da OpenAI
  - [gemini](/pt-br/mod/gemini.md): Cliente do serviço web do Gemini
  - [mistral](/pt-br/mod/mistral.md): Cliente do serviço web do Mistral
  - [moonshot](/pt-br/mod/moonshot.md): Cliente do serviço web do Moonshot
  - [jina](/pt-br/mod/jina.md): Cliente do serviço web da Jina

- Modelos locais e módulos de aplicação:
  - [ollama](/pt-br/mod/ollama.md): Aprimoramento da CLI do Ollama (melhorias interativas em ls, la, run e pull) e cliente do serviço web
  - [llmf](/pt-br/mod/llmf.md): Este módulo oferece gerenciamento de modelos locais e cliente de serviço web de API baseado no llamacpp
  - llava
  - [whisper](/pt-br/mod/whisper.md): Reconhecimento de fala local com IA

- Aplicações:
  - tran: módulo de tradução adequado a vários formatos e a ambientes de processamento em lote (TODO)
  - txt: gerenciamento de conteúdo textual pela linha de comando
  - md: pré-visualização mais elegante de documentos Markdown com realce de sintaxe. (TODO)
  - chat: ferramenta de linha de comando do Chatgpt
  - coco: coco oferece operações relacionadas a código; nossos módulos de linguagem oferecem suporte a `,` e `,,`
  - co: abreviatura de copilot, gera comandos de shell executáveis localmente, de preferência de uma linha só

## Pacotes relacionados de [IA/LLM](/pt-br/pkg/whispercpp.md)

- [how2](/pt-br/pkg/how2.md): how2 é uma ferramenta para encontrar o jeito mais simples de accomplishar uma tarefa no shell Unix.
- [catai](/pt-br/pkg/catai.md): CatAI é um software de linha de comando desenvolvido em TypeScript que permite rodar modelos GGUF (Generalized Galerkin Unstructured Finite element) no próprio computador por uma interface de chat.
- [whispercpp](/pt-br/pkg/whispercpp.md): o whisper.cpp é uma biblioteca leve de reconhecimento de fala inteligente escrita em C/C++, um port do modelo Whisper da OpenAI, projetada para obter a funcionalidade de áudio-para-texto por meio de modelos de deep learning.
- llamafile:

## TODO

Hoje aparecem softwares de IA em excesso e não conseguimos integrar todos eles ao pkg. Abaixo estão listadas primeiro as ferramentas de IA não integradas; os usuários também podem consultar:

- [LocalAI](https://localai.io/basics/getting_started/)
