---
url: /pt-pt/mod/gh/action.md
---
# x gh action

gestão de GitHub Actions

## Exemplos

Listar os fluxos de trabalho de um repositório

```sh
x gh action workflow ls --repo <owner/repo>
```

Listar o resumo das execuções de um fluxo de trabalho

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Listar as execuções de fluxos de trabalho num repositório

```sh
x gh action run ls --repo <owner/repo>
```

Descarregar o artefacto &lt;artifact_id&gt; dos artefactos do repositório &lt;owner/repo&gt; para o caminho local predefinido

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh action workflow](/pt-pt/mod/gh/action-workflow.md) | Gestão de fluxos de trabalho |
| [x gh action run](/pt-pt/mod/gh/action-run.md) | Gestão de execuções |
| [x gh action artifact](/pt-pt/mod/gh/action-artifact.md) | Gestão de artefactos |
