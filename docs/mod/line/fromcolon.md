---
url: /mod/line/fromcolon.md
---
# x line fromcolon

Parse a colon-separated string and print each element on a new line.


::: tip
Scripting: `fromcolon_`
:::


## Examples

Parse colon-separated values, print each on a new line.

```sh
x line fromcolon "a:b:c:d"
```

Parse PATH environment variable.

```sh
x line fromcolon "$PATH"
```

## Usage

```sh
x line fromcolon
```