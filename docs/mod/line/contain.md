---
url: /mod/line/contain.md
---
# x line contain

Check if a file or stdin contains the target string, returns 0 if found.

## Examples

Check if file contains "pattern", print "found" if yes.

```sh
x line contain pattern /path/to/file && echo "found"
```

## Usage

```sh
x line contain
```