---
url: /mod/env/use.md
---
# x env use

Add the specified package to the user environment. Powered by `x pkg use`.

## Examples

Set up using node in the user environment

```sh
x env use node
```

Set up the user environment to use version 1.17.13 of go, pypy3.9-v7.3.9 version of python and v18.12.0 version of node

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

Upgrade all packages used in the user environment to the default version

```sh
x env use --upgrade --all
```

Upgrade the jq, yq, and fzf packages used in the user environment to the default version

```sh
x env use --upgrade jq yq fzf
```

## Usage

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Package and its version, format: &lt;package name&gt;[=&lt;version&gt;] |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | Upgrade the version of the specified package used in the global environment, defaulting to the 'default' version |


### x env use --upgrade

Upgrade the version of the specified package used in the global environment, defaulting to the 'default' version


- **Examples**:

Upgrade all packages used in the user environment to the default version

```sh
x env use --upgrade --all
```

Upgrade the jq, yq, and fzf packages used in the user environment to the default version

```sh
x env use --upgrade jq yq fzf
```

- **Usage**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Package and its version, format: &lt;package_name&gt;[=&lt;version_to_upgrade&gt;] |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | Upgrade the versions of all packages used in the global environment |


### x env use --upgrade --all

Upgrade the versions of all packages used in the global environment


- **Usage**:

```sh
x env use --upgrade --all
```