---
url: /mod/pkg/untry.md
---
# x pkg untry

Cancel the package currently being tryed in the shell session environment

## Examples

Cancel bun and go of `try` in the current shell's session

```sh
x pkg untry bun go
```

## Usage

```sh
x pkg untry [OPTIONS] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | pkg application and its version, format: &lt;package name&gt;=&lt;version number&gt; |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--sphere` |  | sphere name |
| `--sphereroot` |  | sphere root path |
| `--osarch` |  | The system and CPU architecture that the package matches, in the format &lt;os&gt;/&lt;arch&gt;, such as linux/x64. If not specified, the system and CPU architecture of the current environment will be used. |
