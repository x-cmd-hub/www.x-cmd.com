---
url: /mod/env/untry.md
---
# x env untry

Remove the specified package from the current shell session. Powered by `x pkg untry`.

## Examples

Cancel bun and go of `try` in the current shell's session

```sh
x env untry bun go
```

## Usage

```sh
x env untry [OPTIONS] <#n>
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
