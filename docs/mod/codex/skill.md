---
url: /mod/codex/skill.md
---
# x codex skill

Manage skill mechanism in user-level Codex

## Examples

Enable anthropics’ docx skill in the global user environment

```sh
x codex skill use anthropics/docx
```

Disable anthropics’ docx skill in the global user environment

```sh
x codex skill unuse anthropics/docx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | Show the index information of the specified Skill |
| [x codex skill ll](#x-codex-skill-ll) | List available skill templates |
| [x codex skill ls](#x-codex-skill-ls) | List of activated skills |
| [x codex skill add](#x-codex-skill-add) | Add a skill to the user or project |
| [x codex skill rm](#x-codex-skill-rm) | Remove a skill from the user or project |
| [x codex skill use](#x-codex-skill-use) | Enable the specified Skill in the global user environment |
| [x codex skill unuse](#x-codex-skill-unuse) | Disable the specified Skill in the global user environment |
| [x codex skill suggest](#x-codex-skill-suggest) | Generate recommended skills list based on the current project context files. |


### x codex skill info

Show the index information of the specified Skill


- **Usage**:

```sh
x codex skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify the ID of the Skill |


### x codex skill ll

List available skill templates


- **Usage**:

```sh
x codex skill ll
```

### x codex skill ls

List of activated skills


- **Usage**:

```sh
x codex skill ls
```

### x codex skill add

Add a skill to the user or project


- **Usage**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to add |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | Add the skill to the global user environment |


### x codex skill rm

Remove a skill from the user or project


- **Usage**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to remove |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | Remove the skill from the global user environment |


### x codex skill use

Enable the specified Skill in the global user environment


- **Usage**:

```sh
x codex skill use <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID |


### x codex skill unuse

Disable the specified Skill in the global user environment


- **Usage**:

```sh
x codex skill unuse <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID |


### x codex skill suggest

Generate recommended skills list based on the current project context files.


- **Usage**:

```sh
x codex skill suggest
```