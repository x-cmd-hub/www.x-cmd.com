---
url: /mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard is a project developed by the Open Source Security Foundation (OpenSSF) that automates the assessment of the security and best practices compliance of open source projects.

The `x scorecard` module attempts to encapsulate the scorecard.dev API service into simpler commands to help developers and users better use Scorecard to identify potential security risks.


::: tip
Running `x scorecard help` will provide help for the scorecard command
:::


## Examples

Show the OpenSSF Scorecard for the github.com/ossf/scorecard project

```sh
x scorecard info github.com/ossf/scorecard
```

Find OpenSSF Scorecard Supported Open Source Projects

```sh
x scorecard search
```

Open the OpenSSF Scorecard report for the github.com/ossf/scorecard project

```sh
x scorecard open github.com/ossf/scorecard
```

## Usage

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `scorecard` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x scorecard info](/mod/scorecard/info.md) | Display the OpenSSF Scorecard for Open Source Software |
| [x scorecard search](/mod/scorecard/search.md) | Find OpenSSF Scorecard Supported Open Source Projects |
| [x scorecard open](/mod/scorecard/open.md) | Open the OpenSSF Scorecard report for the specified project |
| [x scorecard update](/mod/scorecard/update.md) | Update local scorecard index data |
