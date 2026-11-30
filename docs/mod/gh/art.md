---
url: /mod/gh/art.md
---
# x gh art

shortcut for `x gh action artifact`

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | Interactive UI show artifact by owner |
| [x gh art ll](#x-gh-art-ll) | List artifacts for a repository |
| [x gh art info](#x-gh-art-info) | Get workflow run artifacts detail info |
| [x gh art rm](#x-gh-art-rm) | Remove an repo artifact |
| [x gh art download](#x-gh-art-download) | Download artifact from repo artifacts |


### x gh art ls

Interactive UI show artifact by owner


- **Examples**:

Interactive table displaying workflow information

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh art ls
```

### x gh art ll

List artifacts for a repository


- **Examples**:

Terminal table displaying workflow information

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh art ll
```

### x gh art info

Get workflow run artifacts detail info


- **Examples**:

Get the build artifact details for workflow ID 1587823767 in the x-cmd/xx repository

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh art info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | artifact ID (obtain by `x gh action artifact ls`) |


### x gh art rm

Remove an repo artifact


- **Examples**:

Delete the build artifacts for workflow ID 1587823767 in the x-cmd/xx repository

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh art rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | artifact ID (obtain by `x gh action artifact ls`) |


### x gh art download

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
x gh art download|install <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | artifact ID (obtain by `x gh action artifact ls`) |
