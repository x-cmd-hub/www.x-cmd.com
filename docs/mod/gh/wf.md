---
url: /mod/gh/wf.md
---
# x gh wf

shortcut for `x gh action workflow`

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | Interactive UI show workflow information |
| [x gh wf ll](#x-gh-wf-ll) | List the workflow in a repository |
| [x gh wf view](#x-gh-wf-view) | List workflow runs summary for a workflow |
| [x gh wf run](#x-gh-wf-run) | Run a workflow by creating a workflow_dispatch event |
| [x gh wf disable](#x-gh-wf-disable) | Disable a workflow |
| [x gh wf enable](#x-gh-wf-enable) | Enable a workflow |


### x gh wf ls

Interactive UI show workflow information


- **Usage**:

```sh
x gh wf ls
```

### x gh wf ll

List the workflow in a repository


- **Usage**:

```sh
x gh wf ll
```

### x gh wf view

List workflow runs summary for a workflow


- **Usage**:

```sh
x gh wf view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow ID (obtain by `x gh action workflow ls`) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow &lt;name&gt; or &lt;relative_file_path&gt; or .id=&lt;workflow_id&gt; |


### x gh wf disable

Disable a workflow


- **Usage**:

```sh
x gh wf disable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow ID (obtain by `x gh action workflow ls`) |


### x gh wf enable

Enable a workflow


- **Usage**:

```sh
x gh wf enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | workflow ID (obtain by `x gh action workflow ls`) |
