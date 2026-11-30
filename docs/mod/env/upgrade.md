---
url: /mod/env/upgrade.md
---
# x env upgrade

Upgrade packages in the user environment to the 'default' version. Powered by `x pkg upgrade`.

## Examples

Upgrade all packages used in the user environment to the default version

```sh
x env upgrade --all
```

Upgrade the jq, yq, and fzf packages used in the user environment to the default version

```sh
x env upgrade jq yq fzf
```

## Usage

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x env upgrade --all](#x-env-upgrade-all) | Upgrade the versions of all packages used in the global environment |


### x env upgrade --all

Upgrade the versions of all packages used in the global environment


- **Usage**:

```sh
x env upgrade --all
```