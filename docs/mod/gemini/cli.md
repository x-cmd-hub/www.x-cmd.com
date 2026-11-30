---
url: /mod/gemini/cli.md
---
# x gemini cli

Utilizing Google's officially released Gemini CLI


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | Manage skill mechanism in user-level Gemini CLI |


### x gemini cli skill

Manage skill mechanism in user-level Gemini CLI


- **Examples**:

Enable anthropics’ docx skill in the global user environment

```sh
x gemini cli skill use anthropics/docx
```

Disable anthropics’ docx skill in the global user environment

```sh
x gemini cli skill unuse anthropics/docx
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | Show the index information of the specified Skill |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | List available skill templates |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | List of activated skills |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | Add a skill to the user or project |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | Remove a skill from the user or project |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | Enable the specified Skill in the global user environment |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | Disable the specified Skill in the global user environment |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | Generate recommended skills list based on the current project context files. |


### x gemini cli skill info

Show the index information of the specified Skill


- **Usage**:

```sh
x gemini cli skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify the ID of the Skill |


### x gemini cli skill ll

List available skill templates


- **Usage**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

List of activated skills


- **Usage**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

Add a skill to the user or project


- **Usage**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to add |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | Add the skill to the global user environment |


### x gemini cli skill rm

Remove a skill from the user or project


- **Usage**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID to remove |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--global`, `-g` | Remove the skill from the global user environment |


### x gemini cli skill use

Enable the specified Skill in the global user environment


- **Usage**:

```sh
x gemini cli skill use <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID |


### x gemini cli skill unuse

Disable the specified Skill in the global user environment


- **Usage**:

```sh
x gemini cli skill unuse <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID |


### x gemini cli skill suggest

Generate recommended skills list based on the current project context files.


- **Usage**:

```sh
x gemini cli skill suggest
```