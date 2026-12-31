---
url: /pt-br/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

Tarefa de IA simples não interativa de execução única — executa comandos automaticamente, edita arquivos e sai após processar o prompt


::: tip Escolha entre request e job:
- request: pergunta única, por exemplo "explain code", "generate regex"


- job: tarefas complexas de longo prazo com iteração automática, por exemplo "refactor entire module"
:::

::: tip Aviso de segurança e permissões:
O `x agent request` foi projetado para execução sem supervisão e ativa as permissões de autoexecução da ferramenta de IA:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi etc.: modos yolo / auto-approve correspondentes



Isso significa que a IA executará comandos, lerá/gravará arquivos e modificará código **sem pedir confirmação**.



Recomendado apenas em ambientes isolados, contêineres, CI ou projetos locais com backup.
:::


## Exemplo

Exemplo: pergunta única — explicar o código

```sh
x agent request "Explain this code"
```

Exemplo: ferramenta de IA específica + anexar arquivo de código para revisão

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

Exemplo: anexar vários arquivos para gerar a documentação da API

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

Exemplo: gerar conteúdo e salvá-lo em um arquivo (forçar substituição)

```sh
x agent request --output result.md --overwrite "Write a README"
```

Exemplo: solicitar saída JSON para análise por scripts

```sh
x agent request --json "List all exported functions in this module"
```

Exemplo: vincular o diretório de trabalho, a IA pode ler/gravar arquivos do projeto

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

Exemplo: conversão simples, pular o raciocínio para economizar tokens

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

Exemplo: análise somente leitura, sem modificação de arquivos nem execução de comandos

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

Exemplo: permitir leitura/escrita de arquivos, mas proibir a execução de comandos

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

Exemplo: entrada por pipe + análise por IA

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Uso

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Conteúdo do prompt, suporta descrição de tarefas em linguagem natural |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--harness` |  | Especificar a ferramenta de IA (substitui a configuração padrão) |
| `-f`, `--file` |  | Anexar arquivo ao prompt; o conteúdo do arquivo é injetado no prompt (pode ser usado várias vezes) |
| `-o`, `--output` |  | Salvar a resposta da IA no arquivo especificado; usar com --overwrite para forçar a substituição |
| `--tool` |  | Restrição de granularidade grossa do que a IA pode fazer. 'all' por padrão significa sem restrição.

Compatível apenas com os harnesses x-chat e claude; outros harnesses o ignoram com um aviso.

Valores disponíveis:
- all: sem restrição (padrão), mantém as permissões de autoexecução originais de cada harness
- read-only: apenas leitura/busca (ler arquivos, grep/glob, busca web); sem modificação de arquivos nem execução de comandos
- read-write: read-only + leitura/escrita de arquivos; sem execução de comandos |
| `--stdout-file` |  | Capturar a saída padrão da execução da IA em um arquivo |
| `--stderr-file` |  | Capturar a saída de erro da execução da IA em um arquivo |
| `--timeout` |  | Tempo limite da solicitação em segundos, 0 significa sem limite |
| `--workspace` |  | Vincular o diretório de trabalho, ativar a memória de estado; a IA pode criar/ler arquivos de estado ali |
| `--session-desc` |  | Personalizar a descrição da sessão atual |
| `--reference-workspace` |  | Referenciar um workspace externo como contexto somente leitura; o diretório externo não é modificado |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--overwrite` | Forçar a substituição do arquivo de saída existente (usar com --output) |
| `--debug` | Imprimir JSON bruto e logs de eventos para diagnóstico |
| `--json` | Solicitar saída em formato JSON da IA para análise por scripts |
| `--pipe` | Ler conteúdo do pipe/entrada padrão para adicionar ao prompt |
| `--new-workspace-session` | Vincular o workspace, mas criar uma nova sessão a cada solicitação |
| `--no-thinking` | Ignorar o processo de raciocínio da IA e imprimir o resultado diretamente (economiza tokens) |
