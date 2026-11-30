---
url: /mod/pkg/boot.md
---
# x pkg boot

Setup necessary environment variables for the package. Such as JAVA_HOME for java

## Examples

Set necessary environment variables for node

```sh
x pkg boot node
```

## Usage

```sh
x pkg boot [OPTIONS] <#1> <#2>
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
