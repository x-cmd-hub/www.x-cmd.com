---
url: /mod/gt/repo-push.md
---
# x gt repo push

repo push rule management

## Examples

Setting and turn on push rule that only allow email suffix is '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | Setting repo push rule configure |
| [x gt repo push info](#x-gt-repo-push-info) | Get repo push rule info |


### x gt repo push set

Setting repo push rule configure


- **Examples**:

Setting and turn on push rule that only allow email suffix is '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **Usage**:

```sh
x gt repo push set [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | Setting push email suffix |
| `--commit_message_regex` &lt;regex&gt; | Setting commit message regex |
| `--max_file_size` &lt;size&gt; | Limit single file size(MB, &lt;=100MB) |
| `--restrict_push_own_commit` | Only push your own commits by owner email |
| `--restrict_author_email_suffix` | Turn on only support email suffix push |
| `--restrict_commit_message` | Turn on commit message regex check |
| `--restrict_file_size` | Turn on single file size check |
| `--except_manager` | Turn on repo admin ignore all check |
| `--json`, `-j` | output raw JSON data |


### x gt repo push info

Get repo push rule info


- **Usage**:

```sh
x gt repo push info [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |
