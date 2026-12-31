---
url: /pt-br/mod/buse.md
---
# x buse

O browser-use permite que os usuários controlem o navegador em linguagem natural por meio da IA, traduzindo automaticamente as instruções do usuário em ações do navegador sem precisar escrever código complexo.

Fonte do projeto: https://github.com/browser-use/browser-use


::: tip Você precisa de pelo menos uma chave de API válida de um modelo de IA (como as do OpenAI, Gemini, Grok ou DeepSeek), e a chave deve ser configurada antes do uso. Por exemplo:
- Usando comandos de configuração:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- Ou definindo variáveis de ambiente:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Exemplo

Inicia a interface de terminal interativa onde você pode controlar o navegador com comandos em linguagem natural

```sh
x buse
```

Inicializar a configuração do módulo buse por meio de prompts interativos

```sh
x buse --init
```

Executar uma única tarefa diretamente sem entrar no modo interativo

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

Especificar o uso do modelo GPT

```sh
x buse --model gpt-5-mini
```

## Uso

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--model` |  | Modelo a usar (por exemplo, gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | Largura da janela do navegador |
| `--window-height` |  | Altura da janela do navegador |
| `--user-data-dir` |  | Caminho do diretório de dados do usuário do Chrome |
| `--profile-directory` |  | Especificar qual perfil usar no diretório de dados do usuário |
| `--cdp-url` |  | Conectar-se a uma instância existente do Chrome por URL do CDP |
| `--prompt`, `-p` |  | Executar uma única tarefa via parâmetro prompt |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--debug` | Ativar o log de inicialização detalhado |
| `--headless` | Executar o navegador no modo headless (sem interface) |
| `--mcp` | Executar como servidor MCP (expõe JSON RPC via stdin/stdout) |
| `--version` | Exibir a versão do browser-use |
| `--install` | Instalar o browser-use, o navegador Chromium e todas as dependências de sistema necessárias. |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x buse init](/pt-br/mod/buse/init.md) | Inicializar a configuração do módulo buse através de prompts interativos |
| [x buse cfg](/pt-br/mod/buse/cfg.md) | Gerenciar os arquivos de configuração e as preferências do módulo buse |
| [x buse cur](/pt-br/mod/buse/cur.md) | Gerenciar os valores padrão da sessão buse atual |
