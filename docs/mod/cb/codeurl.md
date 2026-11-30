---
url: /mod/cb/codeurl.md
---
# x cb codeurl

Get Codeberg source url

## Examples

Get the raw file URL of the README.md for the default branch of the x-cmd/x-cmd repository

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

Get the raw file URL of LICENSE/LICENSE.txt on branch X of the x-cmd/x-cmd repository

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Usage

```sh
x cb codeurl <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | The resource address starting with https://codeberg.org |
