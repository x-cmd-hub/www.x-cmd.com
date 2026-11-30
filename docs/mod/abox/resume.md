---
url: /mod/abox/resume.md
---
# x abox resume

Resume the specified abox container


::: tip Resumes a paused container and continues its processes.
If no container name is specified, resumes the container named "abox-0" by default.
:::


## Examples

Resume the default container

```sh
x abox resume
```

Resume container named mybox

```sh
x abox resume mybox
```

## Usage

```sh
x abox resume <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Container name (optional, defaults to abox-0) |
