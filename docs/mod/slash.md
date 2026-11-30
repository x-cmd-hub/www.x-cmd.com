---
url: /mod/slash.md
---
# x slash

Auto-scan commands and skills from multiple agent tool directories, register as shell-runnable /command.

Scanned dirs: .claude, .agents, .codex, .config/opencode, .openclaw

Supports both commands/*.md and skills/*/SKILL.md formats.

Executes via x agent request, not limited to a specific agent platform.

## Examples

Load compiled slash commands

```sh
x slash init
```

List all registered slash commands

```sh
x slash ls
```

Show registration config for the review command

```sh
x slash get review
```

Enable the review command

```sh
x slash enable review
```

Disable the review command

```sh
x slash disable review
```

Check and auto-restore configuration

```sh
x slash check
```

Run a slash command via x slash run

```sh
x slash run review "Check the changes in this PR"
```

Example: review current code changes

```sh
/review "Check the changes in this PR"
```

Example: simplify and refactor complex code

```sh
/simplify "This logic is too complex"
```

Example: run a security audit

```sh
/security-review "Audit the authentication module"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x slash init](/mod/slash/init.md) | Load compiled slash commands during shell startup |
| [x slash ls](/mod/slash/ls.md) | List all registered slash commands |
| [x slash compile](/mod/slash/compile.md) | Compile shell function code |
| [x slash cat](/mod/slash/cat.md) | View current configuration file content |
| [x slash check](/mod/slash/check.md) | Check and auto-restore configuration |
| [x slash get](/mod/slash/get.md) | Get configuration for specified slash command |
| [x slash enable](/mod/slash/enable.md) | Enable specified slash command(s) |
| [x slash disable](/mod/slash/disable.md) | Disable specified slash command(s) |
| [x slash run](/mod/slash/run.md) | Run the specified slash command via x agent request |
