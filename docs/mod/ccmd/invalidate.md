---
url: /mod/ccmd/invalidate.md
---
# x ccmd invalidate

Invalidate specified command's cache, will regenerate on next run

## Examples

Example: clear cache for curl command

```sh
x ccmd invalidate curl
```

Example: clear cache for specific command with arguments

```sh
x ccmd invalidate "curl https://api.example.com"
```

## Usage

```sh
x ccmd invalidate|- <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Command and args to invalidate cache for |
