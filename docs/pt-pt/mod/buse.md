---
url: /pt-pt/mod/buse.md
---
# x buse

O browser-use permite aos utilizadores controlar o navegador em linguagem natural através de IA, traduzindo automaticamente as instruções do utilizador em ações no navegador, sem necessidade de escrever código complexo.

Fonte do projeto: https://github.com/browser-use/browser-use


::: tip Precisas de pelo menos uma chave de API válida de um modelo de IA (como as da OpenAI, Gemini, Grok ou DeepSeek), e a chave tem de ser configurada antes da utilização. Por exemplo:
- Usando comandos de configuração:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- Ou definindo variáveis de ambiente:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Exemplos

Inicia a interface de terminal interativa, onde podes controlar o navegador com comandos em linguagem natural

```sh
x buse
```

Inicializar a configuração do módulo buse através de perguntas interativas

```sh
x buse --init
```

Executar uma única tarefa diretamente sem entrar no modo interativo

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

Especificar a utilização do modelo GPT

```sh
x buse --model gpt-5-mini
```

## Utilização

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--model` |  | Modelo a usar (por exemplo, gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | Largura da janela do navegador |
| `--window-height` |  | Altura da janela do navegador |
| `--user-data-dir` |  | Caminho do diretório de dados de utilizador do Chrome |
| `--profile-directory` |  | Especificar qual o perfil a usar no diretório de dados de utilizador |
| `--cdp-url` |  | Ligar a uma instância existente do Chrome por URL do CDP |
| `--prompt`, `-p` |  | Executar uma única tarefa através do parâmetro prompt |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--debug` | Ativar o log de arranque detalhado |
| `--headless` | Executar o navegador no modo headless (sem interface) |
| `--mcp` | Executar como servidor MCP (expõe JSON RPC via stdin/stdout) |
| `--version` | Mostrar a versão do browser-use |
| `--install` | Instalar o browser-use, o navegador Chromium e todas as dependências de sistema necessárias. |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x buse init](/pt-pt/mod/buse/init.md) | Inicializar a configuração do módulo buse através de perguntas interativas |
| [x buse cfg](/pt-pt/mod/buse/cfg.md) | Gerir os ficheiros de configuração e as preferências do módulo buse |
| [x buse cur](/pt-pt/mod/buse/cur.md) | Gerir os valores predefinidos da sessão buse atual |
