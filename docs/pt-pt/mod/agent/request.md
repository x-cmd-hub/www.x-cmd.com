---
url: /pt-pt/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

Tarefa de IA simples não interativa de execução única — executa comandos automaticamente, edita ficheiros e sai após processar o prompt


::: tip Escolhe entre request e job:
- request: pergunta única, por exemplo "explain code", "generate regex"


- job: tarefas complexas de longo prazo com iteração automática, por exemplo "refactor entire module"
:::

::: tip Aviso de segurança e permissões:
O `x agent request` foi concebido para execução sem supervisão e ativa as permissões de autoexecução da ferramenta de IA:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi etc.: modos yolo / auto-approve correspondentes



Isto significa que a IA executará comandos, lerá/gravará ficheiros e modificará código **sem pedir confirmação**.



Recomendado apenas em ambientes isolados, contentores, CI ou projetos locais com cópia de segurança.
:::


## Exemplos

Exemplo: pergunta única — explicar o código

```sh
x agent request "Explain this code"
```

Exemplo: ferramenta de IA específica + anexar ficheiro de código para revisão

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

Exemplo: anexar vários ficheiros para gerar a documentação da API

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

Exemplo: gerar conteúdo e guardá-lo num ficheiro (forçar substituição)

```sh
x agent request --output result.md --overwrite "Write a README"
```

Exemplo: pedir saída JSON para análise por scripts

```sh
x agent request --json "List all exported functions in this module"
```

Exemplo: associar o diretório de trabalho, a IA pode ler/gravar ficheiros do projeto

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

Exemplo: conversão simples, saltar o raciocínio para poupar tokens

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

Exemplo: análise apenas de leitura, sem modificação de ficheiros nem execução de comandos

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

Exemplo: permitir leitura/escrita de ficheiros, mas proibir a execução de comandos

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

Exemplo: entrada por pipe + análise por IA

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Utilização

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Conteúdo do prompt, permite descrever tarefas em linguagem natural |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--harness` |  | Especificar a ferramenta de IA (substitui a configuração predefinida) |
| `-f`, `--file` |  | Anexar um ficheiro ao prompt; o conteúdo do ficheiro é injetado no prompt (pode ser usado várias vezes) |
| `-o`, `--output` |  | Guardar a resposta da IA no ficheiro especificado; usar com --overwrite para forçar a substituição |
| `--tool` |  | Restrição de granularidade grosseira do que a IA pode fazer. 'all' por defeito significa sem restrição.

Compatível apenas com os harnesses x-chat e claude; os outros harnesses ignoram-no com um aviso.

Valores disponíveis:
- all: sem restrição (predefinição), mantém as permissões de autoexecução originais de cada harness
- read-only: apenas leitura/pesquisa (ler ficheiros, grep/glob, pesquisa web); sem modificação de ficheiros nem execução de comandos
- read-write: read-only + leitura/escrita de ficheiros; sem execução de comandos |
| `--stdout-file` |  | Capturar a saída padrão da execução da IA num ficheiro |
| `--stderr-file` |  | Capturar a saída de erro da execução da IA num ficheiro |
| `--timeout` |  | Tempo limite do pedido em segundos, 0 significa sem limite |
| `--workspace` |  | Associar o diretório de trabalho, ativar a memória de estado; a IA pode criar/ler ficheiros de estado aí |
| `--session-desc` |  | Personalizar a descrição da sessão atual |
| `--reference-workspace` |  | Referenciar um workspace externo como contexto apenas de leitura; o diretório externo não é modificado |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--overwrite` | Forçar a substituição do ficheiro de saída existente (usar com --output) |
| `--debug` | Imprimir JSON bruto e logs de eventos para diagnóstico |
| `--json` | Pedir à IA saída em formato JSON para análise por scripts |
| `--pipe` | Ler conteúdo do pipe/entrada padrão para adicionar ao prompt |
| `--new-workspace-session` | Associar o workspace, mas criar uma nova sessão a cada pedido |
| `--no-thinking` | Ignorar o processo de raciocínio da IA e imprimir o resultado diretamente (poupa tokens) |
