---
url: /mod/feishu/group.md
---
# x feishu group

List Feishu groups, get group info and members

## Examples

List Feishu groups

```sh
x feishu group ls
```

Get info of the specified group

```sh
x feishu group info --chatid <chat_id>
```

List groups in JSON format

```sh
x feishu group ls --json
```

List members of the specified group

```sh
x feishu group member ls --chatid <chat_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | List Feishu groups |
| [x feishu group info](#x-feishu-group-info) | Get basic info of the specified group |
| [x feishu group member](#x-feishu-group-member) | List members of the specified group |


### x feishu group ls

List Feishu groups


- **Examples**:

List all Feishu groups

```sh
x feishu group ls
```

List groups in JSON format

```sh
x feishu group ls --json
```

Sort by creation time ascending

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **Usage**:

```sh
x feishu group ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--sort` &lt;type&gt; | Sort type |
| `--page` &lt;size&gt; | Page size |
| `--json` | Output in JSON format |


### x feishu group info

Get basic info of the specified group


- **Examples**:

Get info of the specified group

```sh
x feishu group info --chatid <chat_id>
```

Get group info in JSON format

```sh
x feishu group info --chatid <chat_id> --json
```

- **Usage**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Group chat_id (can be obtained via `x feishu group ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | Output in JSON format |


### x feishu group member

List members of the specified group


- **Examples**:

List members of the specified group

```sh
x feishu group member ls --chatid <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | List members of the specified group |


### x feishu group member ls

List members of the specified group


- **Examples**:

List members of the specified group chat_id

```sh
x feishu group member ls --chatid <chat_id>
```

List group members in JSON format

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **Usage**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Group chat_id (can be obtained via `x feishu group ls`) |
| `--page` &lt;size&gt; |  | Page size (max 100) |
| `--id-type` &lt;type&gt; |  | Member ID type (open_id / union_id / user_id, default open_id) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | Output in JSON format |
