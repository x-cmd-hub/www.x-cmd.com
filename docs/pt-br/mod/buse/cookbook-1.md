---
url: /pt-br/mod/buse/cookbook-1.md
---

# Controle o navegador com linguagem natural

O `x buse` é um módulo aprimorado para o projeto [browser-use](https://github.com/browser-use/browser-use). Combinando IA e linha de comando, ele permite que você **conduza o navegador para concluir tarefas com apenas um comando em linguagem natural**, como abrir páginas web, buscar conteúdos, tirar screenshots, preencher formulários e até navegar e clicar em botões.

::: tip
Na primeira vez que for usar, é recomendável rodar `x buse --init` para configurar o modelo e as opções padrão
:::

## Pré-requisitos

Antes de usar o `x buse`, certifique-se de que estes requisitos básicos estão atendidos:

::::ul
:::li Instalar o `browser-use` e suas dependências
Incluindo Python, o navegador Chrome do playwright etc. Se o `browser-use` não estiver disponível localmente, o `x buse` o instala automaticamente para você.
:::

:::li Ter uma API Key de um modelo de IA
Pelo menos uma API Key de modelo de IA disponível (como OpenAI, Gemini, Grok, DeepSeek).
:::
::::

## Uso básico

### Abrir o console interativo

```bash
x buse
```

Entre em uma interface TUI interativa e digite comandos em linguagem natural para controlar o navegador diretamente, como "Abra o site oficial da OpenAI e tire um screenshot". O comando será interpretado pelo modelo de IA e o Chrome será conduzido via CDP para realizar cliques, screenshots e outras ações.

### Inicializar a configuração com `--init`

Na primeira vez que for usar, é recomendável executar:

```bash
x buse --init
```

Este comando orienta você a configurar o modelo padrão, se deve usar o modo headless e se deve ativar o modo MCP. Depois da configuração, ele salva tudo no sistema de configuração do x-cmd para uso posterior.

### Executar tarefas com um modelo de IA específico

```bash
x buse --model gpt-4o
```

Se nenhum modelo for especificado explicitamente, o sistema lê a configuração do modelo nas configurações ou usa `gemini-2.0-flash` como padrão.

Você também pode passar outros nomes de modelo via `--model` (desde que tenha configurado a API key correspondente):

::::ul
:::li `gpt-4o`
Modelo da OpenAI
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Modelo do Google
:::

:::li `deepseek-coder`
Modelo da DeepSeek
:::
::::

## Executar tarefas diretamente (modo prompt)

Você pode pular a interface interativa e escrever os comandos de tarefa direto na linha de comando:

```bash
x buse -p "Busque por 'uso de decorators em Python' e tire um screenshot da primeira página de resultados"
```

Isso faz automaticamente:

::::ol
:::li Abrir o navegador
:::

:::li Realizar a busca
:::

:::li Encontrar os resultados e tirar o screenshot
:::

:::li Salvar o arquivo no diretório local
:::
::::

## Recursos avançados

### Executar o navegador em modo headless

Use o modo headless do navegador:

```bash
x buse --headless
```

::: tip
O modo headless é adequado para tarefas de automação, ambientes de CI ou execução de scripts em servidores
:::

### Usar o modo MCP para integração com sistemas

O modo MCP (Machine Command Protocol) expõe uma interface JSON-RPC pela entrada e saída padrão (stdin/stdout).

Isso permite embutir o `x buse` em sistemas maiores, como:

::::ul
:::li Integração com serviços de backend
:::

:::li Acesso a painéis de controle web
:::

:::li Incorporação em plugins do VS Code ou frontends gráficos
:::
::::

Para iniciar o modo MCP:

```bash
x buse --mcp
```

Você pode enviar requisições JSON-RPC padrão pelo stdin, como:

```json
{
  "method": "run",
  "params": {
    "prompt": "Abra o GitHub e tire um screenshot"
  }
}
```

### Parâmetros personalizados do navegador

Você pode personalizar o tamanho da janela do navegador, o diretório do perfil de usuário e outras opções:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

Ou conectar à sua instância do Chrome já aberta (é preciso habilitar a porta de debug):

```bash
x buse --cdp-url http://localhost:9222
```

## Combine com scripts shell para automatizar

Através do formato `x buse -p`, você pode embuti-lo facilmente em scripts bash:

```bash
#!/bin/bash

keyword="$1"

x buse -p "Busque por $keyword e tire um screenshot do primeiro resultado"
```

Depois de salvar como `screenshot.sh`, rode:

```bash
chmod +x screenshot.sh
./screenshot.sh "folha de referência de comandos linux"
```

## Gerenciamento da configuração e API Keys dos modelos

Você pode definir a API key de cada modelo separadamente:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

Ver as configurações atuais:

```bash
x buse --cur
```

Modificar o modelo padrão:

```bash
x buse --cfg set model=gpt-4o
```

## Perguntas frequentes e solução de problemas

::::ul
:::li Aparece o aviso de API Key ausente?
Confirme se você definiu a variável de ambiente `OPENAI_API_KEY` ou configurou a key via `x xxx --cfg set apikey`.
:::

:::li Não consegue tirar screenshot ou clicar?
Pode ser devido a um carregamento incompleto da página ou a uma falha na chamada CDP. Tente rodar no modo não-headless para observar:

```bash
x buse --headless
```
:::
::::
