---
url: /mod/gh/action-artifact.md
---
# x gh action artifact

artifact management

## Examples

List artifacts for a repository

```sh
x gh action artifact ls --repo <owner/repo>
```

Download &lt;artifact_id&gt; artifact from &lt;owner/repo&gt; repo artifacts to local default path

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

Download &lt;artifact_id&gt; artifact from &lt;owner/repo&gt; repo artifacts to local current path

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | Interactive UI show artifact by owner |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | List artifacts for a repository |
| [x gh action artifact info](#x-gh-action-artifact-info) | Get workflow run artifacts detail info |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | Remove an repo artifact |
| [x gh action artifact download](#x-gh-action-artifact-download) | Download artifact from repo artifacts |


### x gh action artifact ls

Interactive UI show artifact by owner


- **Examples**:

Interactive table displaying workflow information

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

List artifacts for a repository


- **Examples**:

Terminal table displaying workflow information

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh action artifact ll
```

### x gh action artifact info

Get workflow run artifacts detail info


- **Examples**:

Get the build artifact details for workflow ID 1587823767 in the x-cmd/xx repository

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh action artifact info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | artifact ID (obtain by `x gh action artifact ls`) |


### x gh action artifact rm

Remove an repo artifact


- **Examples**:

Delete the build artifacts for workflow ID 1587823767 in the x-cmd/xx repository

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh action artifact rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | artifact ID (obtain by `x gh action artifact ls`) |


### x gh action artifact download

Download artifact from repo artifacts


- **Examples**:

Download the build artifacts for workflow run 1587823767 from the x-cmd/xx repository

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

Download the build artifacts for workflow ID 1587823767 from the `x-cmd/xx` repository to the current directory

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Usage**:

```sh
x gh action artifact download|install <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | artifact ID (obtain by `x gh action artifact ls`) |
