---
url: /mod/pkg/unboot.md
---
# x pkg unboot

Clear the environment variables set by the pkg module for the package

## Examples

Clear the environment variables set by the pkg module for node

```sh
x pkg unboot node
```

## Usage

```sh
x pkg unboot [OPTIONS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | package name |
| `#2` | package version, if not specified, the default version is used |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |
