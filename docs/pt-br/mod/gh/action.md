---
url: /pt-br/mod/gh/action.md
---
# x gh action

gerenciamento de GitHub Actions

## Exemplo

Listar os fluxos de trabalho de um repositório

```sh
x gh action workflow ls --repo <owner/repo>
```

Listar o resumo das execuções de um fluxo de trabalho

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Listar as execuções de fluxos de trabalho em um repositório

```sh
x gh action run ls --repo <owner/repo>
```

Baixar o artefato &lt;artifact_id&gt; dos artefatos do repositório &lt;owner/repo&gt; para o caminho local padrão

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh action workflow](/pt-br/mod/gh/action-workflow.md) | Gerenciamento de fluxos de trabalho |
| [x gh action run](/pt-br/mod/gh/action-run.md) | Gerenciamento de execuções |
| [x gh action artifact](/pt-br/mod/gh/action-artifact.md) | Gerenciamento de artefatos |
