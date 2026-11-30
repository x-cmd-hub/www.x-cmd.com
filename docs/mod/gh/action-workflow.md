---
url: /mod/gh/action-workflow.md
---
# x gh action workflow

workflow management

## Examples

List the workflow in a repository

```sh
x gh action workflow ls --repo <owner/repo>
```

List workflow runs summary for a workflow

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

Run a workflow by creating a workflow_dispatch event

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | Interactive UI show workflow information |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | List the workflow in a repository |
| [x gh action workflow view](#x-gh-action-workflow-view) | List workflow runs summary for a workflow |
| [x gh action workflow run](#x-gh-action-workflow-run) | Run a workflow by creating a workflow_dispatch event |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | Disable a workflow |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | Enable a workflow |


### x gh action workflow ls

Interactive UI show workflow information


- **Usage**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

List the workflow in a repository


- **Usage**:

```sh
x gh action workflow ll
```

### x gh action workflow view

List workflow runs summary for a workflow


- **Usage**:

```sh
x gh action workflow view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow ID (obtain by `x gh action workflow ls`) |


### x gh action workflow run

Run a workflow by creating a workflow_dispatch event


- **Examples**:

Run the &lt;workflow_name is Lint&gt; workflow by creating a workflow_dispatch event

```sh
x gh action workflow run --repo <owner/repo> Lint
```

Run &lt;remote file .github/workflows/lint.yml&gt; workflow_dispatch event and use key and values parameter

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

Run a workflow_dispatch event and use key and values parameter from stdin

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **Usage**:

```sh
x gh action workflow run|dispatch <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow &lt;name&gt; or &lt;relative_file_path&gt; or .id=&lt;workflow_id&gt; |


### x gh action workflow disable

Disable a workflow


- **Usage**:

```sh
x gh action workflow disable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow ID (obtain by `x gh action workflow ls`) |


### x gh action workflow enable

Enable a workflow


- **Usage**:

```sh
x gh action workflow enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow ID (obtain by `x gh action workflow ls`) |
