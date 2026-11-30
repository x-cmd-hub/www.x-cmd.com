---
url: /mod/gt/repo-hook.md
---
# x gt repo hook

repo webhooks management

## Examples

Setting default push webhooks for &lt;owner/repo&gt; repo

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Only Setting issue webhooks for &lt;owner/repo&gt; repo

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | List repo webhook |
| [x gt repo hook create](#x-gt-repo-hook-create) | Create repo webhook |
| [x gt repo hook info](#x-gt-repo-hook-info) | Show repo webhook detailed information |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | Edit repo webhook configure |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | Remove repo webhook |
| [x gt repo hook test](#x-gt-repo-hook-test) | Try repo webhook url test connect |


### x gt repo hook ls

List repo webhook


- **Usage**:

```sh
x gt repo hook ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt repo hook create

Create repo webhook


- **Examples**:

Setting default push webhooks for &lt;owner/repo&gt; repo

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Only Setting issue webhooks for &lt;owner/repo&gt; repo

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **Usage**:

```sh
x gt repo hook create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | remote HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | encryption type |
| `--password` &lt;password&gt; | Requesting a URL with password to prevent maliciously request |
| `--no_push_events` | Turn off push code event(default is push code event) |
| `--tag_push_events` | Turn on push tag event |
| `--issues_events` | Turn on create&#124;close issue event |
| `--note_events` | Turn on comment code&#124;issue note event |
| `--merge_requests_events` | Turn on merge request&#124;merged event |
| `--json`, `-j` | output raw JSON data |


### x gt repo hook info

Show repo webhook detailed information


- **Usage**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gt repo hook ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo hook edit

Edit repo webhook configure


- **Usage**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gt repo hook ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | remote HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | encryption type |
| `--password` &lt;password&gt; | Requesting a URL with password to prevent maliciously request |
| `--no_push_events` | Turn off push code event(default is push code event) |
| `--tag_push_events` | Turn on push tag event |
| `--issues_events` | Turn on create&#124;close issue event |
| `--note_events` | Turn on comment code&#124;issue note event |
| `--merge_requests_events` | Turn on merge request&#124;merged event |
| `--json`, `-j` | output raw JSON data |


### x gt repo hook rm

Remove repo webhook


- **Usage**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gt repo hook ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Ignore remove prompt interception |


### x gt repo hook test

Try repo webhook url test connect


- **Usage**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID (obtain by `x gt repo hook ls`) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
