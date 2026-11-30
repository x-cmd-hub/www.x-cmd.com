---
url: /mod/pkg/upgrade.md
---
# x pkg upgrade

Upgrade the version of the specified package used in the global environment, defaulting to the 'default' version

## Examples

Upgrade all packages used in the global environment to the default version

```sh
x pkg upgrade --all
```

Upgrade the jq, yq, and fzf packages used in the global environment to the default version

```sh
x pkg upgrade jq yq fzf
```

## Usage

```sh
x pkg upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Package and its version, format: &lt;package_name&gt;[=&lt;version_to_upgrade&gt;] |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pkg upgrade --all](#x-pkg-upgrade-all) | Upgrade the versions of all packages used in the global environment |


### x pkg upgrade --all

Upgrade the versions of all packages used in the global environment


- **Usage**:

```sh
x pkg upgrade --all
```