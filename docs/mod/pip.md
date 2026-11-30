---
url: /mod/pip.md
---
# x pip

Enhanced pip command


::: info Extends 'pip' options.
See https://pip.pypa.io/en/stable/ official website.

See `x pip help` for more information.
:::


## Usage

```sh
x pip [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `pip` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | Use the interactive UI to select which apps to install |
| [x pip install](#x-pip-install) | Install packages |
| [x pip audit](#x-pip-audit) | Scan the Python environment for packages with known vulnerabilities |


### x pip --nv

Use the interactive UI to select which apps to install


- **Usage**:

```sh
x pip --nv
```

### x pip install

Install packages


- **Usage**:

```sh
x pip install <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | application name |


### x pip audit

Scan the Python environment for packages with known vulnerabilities


- **Usage**:

```sh
x pip audit
```