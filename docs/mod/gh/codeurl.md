---
url: /mod/gh/codeurl.md
---
# x gh codeurl

Get GitHub source url

## Examples

Get the raw file URL of the README.md for the default branch of the x-cmd/x-cmd repository

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

Get the raw file URL of LICENSE/LICENSE.txt on branch X of the x-cmd/x-cmd repository

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

Get the raw file URL of the GitHub-Actions wiki article for the koalaman/shellcheck repository

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Usage

```sh
x gh codeurl <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | The resource address starting with https://github.com |
