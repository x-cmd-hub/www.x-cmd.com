---
url: /mod/gl/repo-hook.md
---
# x gl repo hook

repo hook management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | List repo hook |
| [x gl repo hook info](#x-gl-repo-hook-info) | Output repo hook information |
| [x gl repo hook create](#x-gl-repo-hook-create) | Create repo hook |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | Edit repo hook |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | Remove repo hook |


### x gl repo hook ls

List repo hook


- **Usage**:

```sh
x gl repo hook ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo hook info

Output repo hook information


- **Examples**:

Get the hook information with id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The unique identifier of the hook |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo hook create

Create repo hook


- **Examples**:

Add a hook with url &lt;url&gt; for the &lt;owner/repo&gt; repo

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **Usage**:

```sh
x gl repo hook create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--url` | The hook url |
| `--token` | Secret token to validate received payloads |
| `--push_events_branch_filter` | Trigger hook on push events for matching branches only |
| `--issues_events` | Trigger hook on issues events |
| `--job_events` | Trigger hook on job events |
| `--note_events` | Trigger hook on note events |
| `--push_events` | Trigger hook on push events |
| `--pipeline_events` | Trigger hook on pipeline events |
| `--tag_push_events` | Trigger hook on tag push events |
| `--wiki_page_events` | Trigger hook on wiki events |
| `--deployment_events` | Trigger hook on wiki events |
| `--merge_requests_events` | Trigger hook on wiki events |
| `--enable_ssl_verification` | Do SSL verification when triggering the hook |
| `--confidential_note_events` | Trigger hook on confidential note events |
| `--confidential_issues_events` | Trigger hook on confidential issues events |
| `--json`, `-j` | output raw JSON data |


### x gl repo hook edit

Edit repo hook


- **Examples**:

edit the url will hook id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **Usage**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The unique identifier of the hook |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--url` | The hook url |
| `--token` | Secret token to validate received payloads |
| `--push_events_branch_filter` | Trigger hook on push events for matching branches only |
| `--issues_events` | Trigger hook on issues events |
| `--job_events` | Trigger hook on job events |
| `--note_events` | Trigger hook on note events |
| `--push_events` | Trigger hook on push events |
| `--pipeline_events` | Trigger hook on pipeline events |
| `--releases_events` | Trigger hook on release events |
| `--tag_push_events` | Trigger hook on tag push events |
| `--wiki_events` | Trigger hook on wiki events |
| `--deployment_events` | Trigger hook on wiki events |
| `--merge_requests_events` | Trigger hook on wiki events |
| `--enable_ssl_verification` | Do SSL verification when triggering the hook |
| `--confidential_note_events` | Trigger hook on confidential note events |
| `--confidential_issues_events` | Trigger hook on confidential issues events |
| `--json`, `-j` | output raw JSON data |


### x gl repo hook rm

Remove repo hook


- **Examples**:

Remove the merge request with id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The unique identifier of the hook |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignore remove prompt interception |
