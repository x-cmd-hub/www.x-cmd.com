---
url: /mod/pkg/unuse.md
---
# x pkg unuse

Remove the environment where the specified package has use link

## Examples

Cancel bun and go used by `use`

```sh
x pkg unuse bun go
```

## Usage

```sh
x pkg unuse [OPTIONS] <#n>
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
