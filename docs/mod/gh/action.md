---
url: /mod/gh/action.md
---
# x gh action

GitHub action management

## Examples

List the workflow in a repository

```sh
x gh action workflow ls --repo <owner/repo>
```

List workflow runs summary for a workflow

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

List workflow runs in a repository

```sh
x gh action run ls --repo <owner/repo>
```

Download &lt;artifact_id&gt; artifact from &lt;owner/repo&gt; repo artifacts to local default path

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action workflow](/mod/gh/action-workflow.md) | workflow management |
| [x gh action run](/mod/gh/action-run.md) | runs management |
| [x gh action artifact](/mod/gh/action-artifact.md) | artifact management |
