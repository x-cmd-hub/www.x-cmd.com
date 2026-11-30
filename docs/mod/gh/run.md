---
url: /mod/gh/run.md
---
# x gh run

shortcut for `x gh action run`

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh run ls](#x-gh-run-ls) | Interactive UI show workflow runs information |
| [x gh run ll](#x-gh-run-ll) | Lists workflow runs information in a repository. |
| [x gh run info](#x-gh-run-info) | Get workflow run information |
| [x gh run view](#x-gh-run-view) | List jobs summary for a workflow runs information |
| [x gh run cancel](#x-gh-run-cancel) | Cancel a workflow runs information |
| [x gh run rerun](#x-gh-run-rerun) | Re-run a workflow runs |
| [x gh run browse](#x-gh-run-browse) | Open the workflow runs in the browser |
| [x gh run log](#x-gh-run-log) | View workflow runs log |


### x gh run ls

Interactive UI show workflow runs information


- **Examples**:

Interactive table displaying the workflows of the x-cmd/xx repository

```sh
x gh action run ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh run ls
```

### x gh run ll

Lists workflow runs information in a repository.


- **Examples**:

Terminal table displaying the workflows of the x-cmd/xx repository

```sh
x gh action run ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh run ll
```

### x gh run info

Get workflow run information


- **Examples**:

Show workflow run information for run ID 9458657731 in the x-cmd/xx repository

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh run view

List jobs summary for a workflow runs information


- **Examples**:

Show job information for workflow run with ID 9458657731 in the x-cmd/xx repository

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh run cancel

Cancel a workflow runs information


- **Examples**:

Cancel job information for workflow run with ID 9458657731 in the x-cmd/xx repository

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run cancel <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh run rerun

Re-run a workflow runs


- **Examples**:

Re-run job information for workflow run with ID 9458657731 in the x-cmd/xx repository

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run rerun <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh run browse

Open the workflow runs in the browser


- **Examples**:

Open the job information for workflow run with ID `9458657731` in the `x-cmd/xx` repository using a web browser.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |


### x gh run log

View workflow runs log


- **Examples**:

View the run logs for the workflow run with ID 9458657731 in the x-cmd/xx repository.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run log <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | run ID (obtain by `x gh action run ls`) |
