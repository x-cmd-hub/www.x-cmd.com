---
url: /mod/gt/repo-tag.md
---
# x gt repo tag

repo tag management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | List repo tag |
| [x gt repo tag create](#x-gt-repo-tag-create) | Create repo tag |


### x gt repo tag ls

List repo tag


- **Usage**:

```sh
x gt repo tag ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt repo tag create

Create repo tag


- **Usage**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | create tag name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | starting point branch name |
| `--message` &lt;tag_msg&gt; | tag message |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |
