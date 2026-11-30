---
url: /mod/env/try.md
---
# x env try

Use the specified package temporarily in the current shell session. Powered by `x pkg try`.

## Examples

Use the default version of jq in the current shell's session

```sh
x env try jq
```

Use the default version of bun and the 1.17.13 version of go in the current shell's session

```sh
x env try bun go=1.17.13
```

## Usage

```sh
x env try [OPTIONS] <#n>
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
