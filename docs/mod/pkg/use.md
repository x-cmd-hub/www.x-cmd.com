---
url: /mod/pkg/use.md
---
# x pkg use

Set the specified package to the global environment for use

## Examples

Set up using node in the global environment

```sh
x pkg use node
```

Set up the global environment to use version 1.17.13 of go, pypy3.9-v7.3.9 version of python and v18.12.0 version of node

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## Usage

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade](#x-pkg-use-upgrade) | Upgrade the version of the specified package used in the global environment, defaulting to the 'default' version |


### x pkg use --upgrade

Upgrade the version of the specified package used in the global environment, defaulting to the 'default' version


- **Examples**:

Upgrade all packages used in the global environment to the default version

```sh
x pkg use --upgrade --all
```

Upgrade the jq, yq, and fzf packages used in the global environment to the default version

```sh
x pkg use --upgrade jq yq fzf
```

- **Usage**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | Upgrade the versions of all packages used in the global environment |


### x pkg use --upgrade --all

Upgrade the versions of all packages used in the global environment


- **Usage**:

```sh
x pkg use --upgrade --all
```