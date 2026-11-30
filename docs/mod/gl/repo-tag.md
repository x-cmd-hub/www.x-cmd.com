---
url: /mod/gl/repo-tag.md
---
# x gl repo tag

repo tag management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | List repo tag |
| [x gl repo tag info](#x-gl-repo-tag-info) | Show repo tag info |
| [x gl repo tag create](#x-gl-repo-tag-create) | Create repo tag |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | Remove repo tag |


### x gl repo tag ls

List repo tag


- **Usage**:

```sh
x gl repo tag ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--order_by` | Return tags ordered by name or updated fields. Default is updated |
| `--sort` | Return tags sorted in asc or desc order. Default is desc |
| `--include_html_description` | Return list of tags matching the search criteria |
| `--json`, `-j` | output raw JSON data |


### x gl repo tag info

Show repo tag info


- **Usage**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the tag |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo tag create

Create repo tag


- **Usage**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the tag |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--ref` | Create tag using commit SHA, another tag name, or branch name |
| `--message` | Creates annotated tag |
| `--json`, `-j` | output raw JSON data |


### x gl repo tag rm

Remove repo tag


- **Usage**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of the tag |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignore remove prompt interception |
