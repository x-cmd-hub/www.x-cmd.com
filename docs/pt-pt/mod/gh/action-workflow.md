---
url: /pt-pt/mod/gh/action-workflow.md
---
# x gh action workflow

Gestão de fluxos de trabalho

## Exemplos

Listar os fluxos de trabalho de um repositório

```sh
x gh action workflow ls --repo <owner/repo>
```

Listar o resumo das execuções de um fluxo de trabalho

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Executar um fluxo de trabalho criando um evento workflow_dispatch

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | Interface interativa para mostrar informações do fluxo de trabalho |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | Listar os fluxos de trabalho de um repositório |
| [x gh action workflow view](#x-gh-action-workflow-view) | Listar o resumo de execuções de um fluxo de trabalho |
| [x gh action workflow run](#x-gh-action-workflow-run) | Executar um fluxo de trabalho criando um evento workflow_dispatch |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | Desativar um fluxo de trabalho |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | Ativar um fluxo de trabalho |


### x gh action workflow ls

Interface interativa para mostrar informações do fluxo de trabalho


- **Utilização**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

Listar os fluxos de trabalho de um repositório


- **Utilização**:

```sh
x gh action workflow ll
```

### x gh action workflow view

Listar o resumo de execuções de um fluxo de trabalho


- **Utilização**:

```sh
x gh action workflow view|v <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do fluxo de trabalho (obtido com `x gh action workflow ls`) |


### x gh action workflow run

Executar um fluxo de trabalho criando um evento workflow_dispatch


- **Exemplos**:

Executar o fluxo de trabalho &lt;workflow_name é Lint&gt; criando um evento workflow_dispatch

```sh
x gh action workflow run --repo <owner/repo> Lint
```

Executar o evento workflow_dispatch de &lt;arquivo remoto .github/workflows/lint.yml&gt; e usar parâmetros de chave e valor

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

Executar um evento workflow_dispatch e usar os parâmetros de chave e valor da entrada padrão

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **Utilização**:

```sh
x gh action workflow run|dispatch <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;name&gt; do fluxo de trabalho ou &lt;relative_file_path&gt; ou .id=&lt;workflow_id&gt; |


### x gh action workflow disable

Desativar um fluxo de trabalho


- **Utilização**:

```sh
x gh action workflow disable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do fluxo de trabalho (obtido com `x gh action workflow ls`) |


### x gh action workflow enable

Ativar um fluxo de trabalho


- **Utilização**:

```sh
x gh action workflow enable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do fluxo de trabalho (obtido com `x gh action workflow ls`) |
