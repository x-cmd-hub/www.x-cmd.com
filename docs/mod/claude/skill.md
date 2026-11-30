---
url: /mod/claude/skill.md
---
# x claude skill

Manage Claude skills

## Examples

List available skill templates

```sh
x claude skill ll
```

List skills in user and project directories

```sh
x claude skill ls
```

Add anthropics’ docx skill to the current project environment

```sh
x claude skill add anthropics/docx
```

Enable anthropics’ docx skill in the global user environment

```sh
x claude skill use anthropics/docx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | Show the index information of the specified Skill |
| [x claude skill ll](#x-claude-skill-ll) | List available skill templates |
| [x claude skill ls](#x-claude-skill-ls) | List all skills available in user and project scopes |
| [x claude skill add](#x-claude-skill-add) | Add a skill to the user or project |
| [x claude skill rm](#x-claude-skill-rm) | Remove a skill from the user or project |
| [x claude skill use](#x-claude-skill-use) | Enable the specified skill in the global user environment, equivalent to add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | Disable the specified skill in the global user environment, equivalent to rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | Generate recommended skills list based on the current project context files. |


### x claude skill info

Show the index information of the specified Skill


- **Usage**:

```sh
x claude skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify the ID of the Skill |


### x claude skill ll

List available skill templates


- **Usage**:

```sh
x claude skill ll
```

### x claude skill ls

List all skills available in user and project scopes


- **Usage**:

```sh
x claude skill ls
```

### x claude skill add

Add a skill to the user or project


- **Usage**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to add |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | Add the skill to the global user environment |


### x claude skill rm

Remove a skill from the user or project


- **Usage**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to remove |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | Remove the skill from the global user environment |


### x claude skill use

Enable the specified skill in the global user environment, equivalent to add --global


- **Usage**:

```sh
x claude skill use <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to add |


### x claude skill unuse

Disable the specified skill in the global user environment, equivalent to rm --global


- **Usage**:

```sh
x claude skill unuse <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to remove |


### x claude skill suggest

Generate recommended skills list based on the current project context files.


- **Usage**:

```sh
x claude skill suggest
```