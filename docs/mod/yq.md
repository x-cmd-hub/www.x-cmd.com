---
url: /mod/yq.md
---
# x yq

yq (YAML Query) is a lightweight processor for YAML, JSON, and XML, primarily used for querying and extracting YAML data.

`x yq` is an enhancement module based on the yq command, designed to improve the yq user experience. The specific enhancements are as follows:
1. Simplified yq command installation: If yq is not found in the current environment, `x yq` will download and install yq through the x-cmd pkg system in a way that does not affect the user's environment.
2. Provides the `repl` command: This offers an interactive way to read and explore YAML data using fzf.

## Examples

Enable interactive mode to process the results of the `x ascii --yml` command.

```sh
x ascii --yml | x yq r
```

Enable interactive mode to process test.yml

```sh
x yq r test.yml
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x yq repl](/mod/yq/repl.md) | Read and explore YAML data using an interactive YAML viewer |
| [x yq --cmd](/mod/yq/--cmd.md) | Run the yq command directly |
