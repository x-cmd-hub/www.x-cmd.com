---
url: /mod/slash/run.md
---
# x slash run

Run the specified slash command via x agent request

## Examples

Example: run review with a description

```sh
x slash run review "Check the changes in this PR"
```

Example: run directly with a descriptive statement

```sh
/review "Check the changes in this PR"
```

Example: show review metadata

```sh
/review --info
```

Example: show review full content

```sh
/review --cat
```

## Usage

```sh
x slash run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Slash command name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--info` | Show slash command metadata without executing |
| `--cat` | Show slash command full content without executing |
| `--debug` | Enable debug mode, output real-time JSON parsing and event logs |
| `--quick` | As fast as possible, reduce the thinking process |
