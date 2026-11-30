---
url: /mod/gl/repo-label.md
---
# x gl repo label

repo label management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | List repo label |
| [x gl repo label create](#x-gl-repo-label-create) | Create repo label |
| [x gl repo label get](#x-gl-repo-label-get) | Get a single label |
| [x gl repo label rm](#x-gl-repo-label-rm) | Delete a label |


### x gl repo label ls

List repo label


- **Usage**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--with_counts` |  | Whether or not to include issue and merge request counts |
| `--include_ancestor_groups` |  | Return list of labels matching the search criteria |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--search` | Keyword to filter labels by |
| `--json`, `-j` | output raw JSON data |


### x gl repo label create

Create repo label


- **Usage**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The name of a label |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--color` | The color of the label given in 6-digit hex notation with leading # sign |
| `--description` | The description of the label |
| `--priority` | The priority of the label. Must be greater or equal than zero or null to remove the priority |
| `--json`, `-j` | output raw JSON data |


### x gl repo label get

Get a single label


- **Usage**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | Return list of labels matching the search criteria |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--label_id` | The ID or title of a project’s label |
| `--json`, `-j` | output raw JSON data |


### x gl repo label rm

Delete a label


- **Usage**:

```sh
x gl repo label rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--label_id` | The ID or title of a project’s label |
| `--yes`, `-y` | Ignore remove prompt interception |
