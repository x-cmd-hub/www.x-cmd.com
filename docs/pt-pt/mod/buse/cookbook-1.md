---
url: /pt-pt/mod/buse/cookbook-1.md
---

# Controla o navegador com linguagem natural

O `x buse` é um módulo melhorado para o projeto [browser-use](https://github.com/browser-use/browser-use). Combinando IA e linha de comandos, ele permite que tu **conduza o navegador para concluir tarefas com apenas um comando em linguagem natural**, como abrir páginas web, procurar conteúdos, tirar screenshots, preencher formulários e até navegar e clicar em botões.

::: tip
Na primeira vez que for usar, é recomendável executar `x buse --init` para configurar o modelo e as opções predefinidas
:::

## Pré-requisitos

Antes de usar o `x buse`, certifica-te de que estes requisitos básicos estão atendidos:

::::ul
:::li Instalar o `browser-use` e as tuas dependências
Incluindo Python, o navegador Chrome do playwright etc. Se o `browser-use` não estiver disponível localmente, o `x buse` o instala automaticamente para ti.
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

Entra numa interface TUI interativa e digita comandos em linguagem natural para controlar o navegador diretamente, como "Abre o site oficial da OpenAI e tire um screenshot". O comando será interpretado pelo modelo de IA e o Chrome será conduzido via CDP para realizar cliques, screenshots e outras ações.

### Inicializar a configuração com `--init`

Na primeira vez que for usar, é recomendável executar:

```bash
x buse --init
```

Este comando orienta tu a configurar o modelo predefinido, se deve usar o modo headless e se deve ativar o modo MCP. Depois da configuração, ele guarda tudo no sistema de configuração do x-cmd para uso posterior.

### Executar tarefas com um modelo de IA específico

```bash
x buse --model gpt-4o
```

Se nenhum modelo for especificado explicitamente, o sistema lê a configuração do modelo nas configurações ou usa `gemini-2.0-flash` como padrão.

Tu também podes passar outros nomes de modelo via `--model` (desde que tenha configurado a API key correspondente):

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

Tu podes saltar a interface interativa e escrever os comandos de tarefa direto na linha de comandos:

```bash
x buse -p "Busque por 'uso de decorators em Python' e tire um screenshot da primeira página de resultados"
```

Isso faz automaticamente:

::::ol
:::li Abrir o navegador
:::

:::li Realizar a pesquisa
:::

:::li Encontrar os resultados e tirar o screenshot
:::

:::li guardar o ficheiro no diretório local
:::
::::

## Recursos avançados

### Executar o navegador em modo headless

Usa o modo headless do navegador:

```bash
x buse --headless
```

::: tip
O modo headless é adequado para tarefas de automação, ambientes de CI ou execução de scripts em servidores
:::

### Usar o modo MCP para integração com sistemas

O modo MCP (Machine Command Protocol) expõe uma interface JSON-RPC pela entrada e saída predefinida (stdin/stdout).

Isso permite embutir o `x buse` em sistemas maiores, como:

::::ul
:::li Integração com serviços de backend
:::

:::li Acesso a painéis de controlo web
:::

:::li Incorporação em plugins do VS Code ou frontends gráficos
:::
::::

Para iniciar o modo MCP:

```bash
x buse --mcp
```

Tu podes enviar requisições JSON-RPC padrão pelo stdin, como:

```json
{
  "method": "run",
  "params": {
    "prompt": "Abra o GitHub e tire um screenshot"
  }
}
```

### Parâmetros personalizados do navegador

Tu podes personalizar o tamanho da janela do navegador, o diretório do perfil de utilizador e outras opções:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

Ou conectar à tua instância do Chrome já aberta (é preciso ativar a porta de debug):

```bash
x buse --cdp-url http://localhost:9222
```

## Combina com scripts shell para automatizar

Através do formato `x buse -p`, tu podes embuti-lo facilmente em scripts bash:

```bash
#!/bin/bash

keyword="$1"

x buse -p "Busque por $keyword e tire um screenshot do primeiro resultado"
```

Depois de guardar como `screenshot.sh`, executa:

```bash
chmod +x screenshot.sh
./screenshot.sh "folha de referência de comandos linux"
```

## Gestão da configuração e API Keys dos modelos

Tu podes definir a API key de cada modelo separadamente:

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

Modificar o modelo predefinido:

```bash
x buse --cfg set model=gpt-4o
```

## Perguntas frequentes e solução de problemas

::::ul
:::li Aparece o aviso de API Key ausente?
Confirma se tu definiste a variável de ambiente `OPENAI_API_KEY` ou configurou a key via `x xxx --cfg set apikey`.
:::

:::li Não consegue tirar screenshot ou clicar?
Pode ser devido a um carregamento incompleto da página ou a uma falha na chamada CDP. Tenta executar no modo não-headless para observar:

```bash
x buse --headless
```
:::
::::
