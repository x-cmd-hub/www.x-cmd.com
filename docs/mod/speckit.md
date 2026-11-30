---
url: /mod/speckit.md
---
# x speckit

An enhancement module for Spec Kit, designed to help users quickly install and use its core component, the Specify CLI (command: specify).

Spec Kit is a tool for Spec-Driven Development that guides developers and AI tools to standardize the 'requirement → plan → task → implementation' workflow.

This methodology aims to eliminate the uncertainty of 'gut-feeling programming,' ensuring that every step of the development process is tightly aligned with the initial goals, thereby achieving highly predictable, high-quality outcomes.

## Examples

Initialize in current directory (interactive AI selection)

```sh
x speckit init
```

Initialize with Claude assistant

```sh
x speckit init my-project --ai claude
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x speckit init](/mod/speckit/init.md) | Initialize a new Specify project from the latest template (equivalent to `x speckit specify init`) |
| [x speckit check](/mod/speckit/check.md) | Check that all required tools are installed |
| [x speckit specify](/mod/speckit/specify.md) | Use specify command |
