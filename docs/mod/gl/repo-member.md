---
url: /mod/gl/repo-member.md
---
# x gl repo member

repo member management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | List repo member |
| [x gl repo member info](#x-gl-repo-member-info) | Show repo member user info |
| [x gl repo member add](#x-gl-repo-member-add) | Add repo member |
| [x gl repo member edit](#x-gl-repo-member-edit) | Update repo member |
| [x gl repo member rm](#x-gl-repo-member-rm) | Remove repo member |


### x gl repo member ls

List repo member


- **Usage**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--query` | Search for specific users |
| `--skip_users` | Filter out users with the specified ID |
| `--show_seat_info` | Show seat information for users |
| `--page` | target page |
| `--per_page` | per page data number |
| `--json`, `-j` | output raw JSON data |


### x gl repo member info

Show repo member user info


- **Usage**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo member add

Add repo member


- **Examples**:

Add &lt;user_path&gt; user as developer(30 access level) to &lt;owner/repo&gt; repo

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **Usage**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |
| `#n` |  |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | A valid access level |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--expires_at` | A date string in the format YEAR-MONTH-DAY |
| `--invite_source` | The source of the invitation that starts the member creation process |
| `--tasks_to_be_done` | Tasks the inviter wants the member to focus on |
| `--tasks_repo_id` | The project ID in which to create the task issues |
| `--json`, `-j` | output raw JSON data |


### x gl repo member edit

Update repo member


- **Usage**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | A valid access level |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--expires_at` | A date string in the format YEAR-MONTH-DAY |
| `--json`, `-j` | output raw JSON data |


### x gl repo member rm

Remove repo member


- **Usage**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; or .id=&lt;user_id&gt; |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--unassign_issuables` | unassign issuables |
| `--yes`, `-y` | Ignore remove prompt interception |
