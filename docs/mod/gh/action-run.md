---
url: /mod/gh/action-run.md
---
# x gh action run

runs management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action run ls](#x-gh-action-run-ls) | Interactive UI show workflow runs information |
| [x gh action run ll](#x-gh-action-run-ll) | Lists workflow runs information in a repository. |
| [x gh action run info](#x-gh-action-run-info) | Get workflow run information |
| [x gh action run view](#x-gh-action-run-view) | List jobs summary for a workflow runs information |
| [x gh action run cancel](#x-gh-action-run-cancel) | Cancel a workflow runs information |
| [x gh action run rerun](#x-gh-action-run-rerun) | Re-run a workflow runs |
| [x gh action run browse](#x-gh-action-run-browse) | Open the workflow runs in the browser |
| [x gh action run log](#x-gh-action-run-log) | View workflow runs log |


### x gh action run ls

Interactive UI show workflow runs information


- **Examples**:

Interactive table displaying the workflows of the x-cmd/xx repository

```sh
x gh action run ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh action run ls
```

### x gh action run ll

Lists workflow runs information in a repository.


- **Examples**:

Terminal table displaying the workflows of the x-cmd/xx repository

```sh
x gh action run ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh action run ll
```

### x gh action run info

Get workflow run information


- **Examples**:

Show workflow run information for run ID 9458657731 in the x-cmd/xx repository

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh action run info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh action run view

List jobs summary for a workflow runs information


- **Examples**:

Show job information for workflow run with ID 9458657731 in the x-cmd/xx repository

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh action run view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh action run cancel

Cancel a workflow runs information


- **Examples**:

Cancel job information for workflow run with ID 9458657731 in the x-cmd/xx repository

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh action run cancel <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh action run rerun

Re-run a workflow runs


- **Examples**:

Re-run job information for workflow run with ID 9458657731 in the x-cmd/xx repository

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh action run rerun <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh action run browse

Open the workflow runs in the browser


- **Examples**:

Open the job information for workflow run with ID `9458657731` in the `x-cmd/xx` repository using a web browser.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh action run browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh action run log

View workflow runs log


- **Examples**:

View the run logs for the workflow run with ID 9458657731 in the x-cmd/xx repository.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh action run log <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |
