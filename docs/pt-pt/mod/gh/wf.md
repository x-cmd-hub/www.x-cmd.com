---
url: /pt-pt/mod/gh/wf.md
---
# x gh wf

atalho para `x gh action workflow`

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | Interface interativa para mostrar informações do fluxo de trabalho |
| [x gh wf ll](#x-gh-wf-ll) | Listar os fluxos de trabalho de um repositório |
| [x gh wf view](#x-gh-wf-view) | Listar o resumo de execuções de um fluxo de trabalho |
| [x gh wf run](#x-gh-wf-run) | Executar um fluxo de trabalho criando um evento workflow_dispatch |
| [x gh wf disable](#x-gh-wf-disable) | Desativar um fluxo de trabalho |
| [x gh wf enable](#x-gh-wf-enable) | Ativar um fluxo de trabalho |


### x gh wf ls

Interface interativa para mostrar informações do fluxo de trabalho


- **Utilização**:

```sh
x gh wf ls
```

### x gh wf ll

Listar os fluxos de trabalho de um repositório


- **Utilização**:

```sh
x gh wf ll
```

### x gh wf view

Listar o resumo de execuções de um fluxo de trabalho


- **Utilização**:

```sh
x gh wf view|v <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do fluxo de trabalho (obtido com `x gh action workflow ls`) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;name&gt; do fluxo de trabalho ou &lt;relative_file_path&gt; ou .id=&lt;workflow_id&gt; |


### x gh wf disable

Desativar um fluxo de trabalho


- **Utilização**:

```sh
x gh wf disable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do fluxo de trabalho (obtido com `x gh action workflow ls`) |


### x gh wf enable

Ativar um fluxo de trabalho


- **Utilização**:

```sh
x gh wf enable <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do fluxo de trabalho (obtido com `x gh action workflow ls`) |
