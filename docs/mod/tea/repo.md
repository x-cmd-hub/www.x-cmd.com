---
url: /mod/tea/repo.md
---
# x tea repo

repository management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | Interactive UI show repo by owner |
| [x tea repo ll](#x-tea-repo-ll) | terminal table  show repo by owner |
| [x tea repo info](#x-tea-repo-info) | Show information of repo |
| [x tea repo cl](#x-tea-repo-cl) | clone repo |
| [x tea repo create](#x-tea-repo-create) | Create repo |
| [x tea repo edit](#x-tea-repo-edit) | Edit repo configure |
| [x tea repo tag](#x-tea-repo-tag) | List repo tag list |
| [x tea repo team](#x-tea-repo-team) | List repo team list |
| [x tea repo rm](#x-tea-repo-rm) | Remove repo |
| [x tea repo collaborator](#x-tea-repo-collaborator) | repo collaborator management |
| [x tea repo branch](#x-tea-repo-branch) | repo branch management |
| [x tea repo pr](#x-tea-repo-pr) | repo pull request management |
| [x tea repo hook](#x-tea-repo-hook) | repo webhooks management |
| [x tea repo release](#x-tea-repo-release) | repo release management |


### x tea repo ls

Interactive UI show repo by owner



`x tea repo ls` is multi-command merge sugar to conveniently use
* `x tea user repo ls`
* `x tea org repo ls`



If you need more control options, Please use them


- **Examples**:

Output as list current user repos

```sh
x tea repo ls
```

List the organization's repos using an interactive UI

```sh
x tea repo ls <org_path>
```

- **Usage**:

```sh
x tea repo ls
```

### x tea repo ll

terminal table  show repo by owner


- **Usage**:

```sh
x tea repo ll
```

### x tea repo info

Show information of repo


- **Usage**:

```sh
x tea repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo cl

clone repo


- **Usage**:

```sh
x tea repo cl|clone <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

Create repo



`x tea repo create` is multi-command merge sugar to conveniently use
* `x tea user repo create`
* `x tea org repo create`

If you need more control options or using in script, Please use them


- **Examples**:

Create a public repository called x-cmd

```sh
x tea repo create --access public x-cmd
```

- **Usage**:

```sh
x tea repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

Edit repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x tea repo edit --access private user/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Usage**:

```sh
x tea repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo tag

List repo tag list


- **Usage**:

```sh
x tea repo tag
```

### x tea repo team

List repo team list


- **Usage**:

```sh
x tea repo team
```

### x tea repo rm

Remove repo


- **Usage**:

```sh
x tea repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo collaborator

repo collaborator management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | Interactive UI show repo collaborator |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | Termial table show repo collaborator |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | Add repo collaborator |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | Edit repo collaborator role |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | Remove repo collaborator |


### x tea repo collaborator ls

Interactive UI show repo collaborator


- **Examples**:

List &lt;owner&gt;/&lt;repo&gt; repo collaborator with interactive UI

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Usage**:

```sh
x tea repo collaborator|c ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | target page |
| `--limit` &lt;num&gt; | per page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x tea repo collaborator ll

Termial table show repo collaborator


- **Examples**:

List &lt;owner&gt;/&lt;repo&gt; repo collaborator with Termial table

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Usage**:

```sh
x tea repo collaborator|c ll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | target page |
| `--limit` &lt;num&gt; | per page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x tea repo collaborator add

Add repo collaborator


- **Examples**:

Add &lt;user&gt; collaborator to &lt;org&gt;/&lt;repo&gt;. And the permission is push

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x tea repo collaborator edit

Edit repo collaborator role


- **Usage**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x tea repo collaborator rm

Remove repo collaborator


- **Usage**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x tea repo branch

repo branch management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | Interactive UI show repo branch |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | Termial table shows repo branch |
| [x tea repo branch info](#x-tea-repo-branch-info) | Show the branch detail info |
| [x tea repo branch create](#x-tea-repo-branch-create) | Create repo branch |
| [x tea repo branch default](#x-tea-repo-branch-default) | Setup repo default branch |


### x tea repo branch ls

Interactive UI show repo branch


- **Examples**:

Using an interactive UI, list all branches of the x-cmd/x-cmd repository

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

Termial table shows repo branch


- **Examples**:

Using an termianl table, list all branches of the x-cmd/x-cmd repository

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea repo branch ll
```

### x tea repo branch info

Show the branch detail info


- **Examples**:

List the details of the main branch in the x-cmd/x-cmd repository

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Usage**:

```sh
x tea repo branch info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x tea repo branch create

Create repo branch


- **Usage**:

```sh
x tea repo branch create
```

### x tea repo branch default

Setup repo default branch


- **Usage**:

```sh
x tea repo branch default <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x tea repo pr

repo pull request management


- **Examples**:

List state is open pull requests

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | List pull requests |
| [x tea repo pr create](#x-tea-repo-pr-create) | Create pull request |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | Edit pull request |
| [x tea repo pr info](#x-tea-repo-pr-info) | Show pull request info |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | Merge pull request |
| [x tea repo pr view](#x-tea-repo-pr-view) | Use browser to open the pull request |


### x tea repo pr ls

List pull requests


- **Examples**:

List state is open pull requests

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Usage**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Filter pulls by state |
| `--sort` &lt;way&gt; |  | Sort pull requests |
| `--labels` &lt;labels&gt; |  | issue labels |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--milestone` &lt;id&gt; | milestone number |
| `--page` &lt;num&gt; | target page |
| `--limit` &lt;num&gt; | per page data number |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x tea repo pr create

Create pull request


- **Examples**:

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Usage**:

```sh
x tea repo pr create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | pull request title |
| `--head` &lt;branch&gt; | source branch |
| `--base` &lt;branch&gt; | target branch |
| `--body` &lt;content&gt; | pull request content |
| `--due_date` &lt;timestamp&gt; | due date |
| `--assignee` &lt;assignee&gt; | User responsible for this pull request |
| `--assignees` &lt;array&gt; | User responsible for this pull request |
| `--milestone` &lt;id&gt; | milestone number |
| `--labels` &lt;labels&gt; | labels |
| `--json`, `-j` | output raw JSON data |


### x tea repo pr edit

Edit pull request


- **Usage**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | pull request state |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | pull request title |
| `--base` &lt;branch&gt; | target branch |
| `--body` &lt;content&gt; | pull request content |
| `--due_date` &lt;timestamp&gt; | due date |
| `--unset_due_date` | unset due date |
| `--assignee` &lt;assignee&gt; | User responsible for this pull request |
| `--assignees` &lt;array&gt; | User responsible for this pull request |
| `--milestone` &lt;id&gt; | milestone number |
| `--labels` &lt;labels&gt; | labels |
| `--allow_maintainer_edit` | allow maintainer edit |
| `--json`, `-j` | output raw JSON data |


### x tea repo pr info

Show pull request info


- **Usage**:

```sh
x tea repo pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x tea repo pr merge

Merge pull request


- **Examples**:

Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | merge method |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--MergeCommitID` &lt;string&gt; | Merge commit ID |
| `--MergeMessageField` &lt;string&gt; | Merge message field |
| `--MergeTitleField` &lt;string&gt; | Merge title field |
| `--head_commit_id` &lt;string&gt; | Head commit id |
| `--force_merge` | Force merge |
| `--delete_branch_after_merge` | Delete branch after merge |
| `--merge_when_checks_succeed` | merge when checks succeed |


### x tea repo pr view

Use browser to open the pull request


- **Usage**:

```sh
x tea repo pr view <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x tea repo hook

repo webhooks management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | List repo webhook |
| [x tea repo hook create](#x-tea-repo-hook-create) | Create repo webhook |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | Edit repo webhook configure |
| [x tea repo hook info](#x-tea-repo-hook-info) | Show repo webhook detailed information |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | Remove repo webhook |


### x tea repo hook ls

List repo webhook


- **Usage**:

```sh
x tea repo hook ls
```

### x tea repo hook create

Create repo webhook


- **Usage**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Requtest content_type |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | The URL to which the payloads will be delivered |
| `--type` &lt;type&gt; | Webhook types |
| `--events` &lt;events(separator ,)&gt; | events the hook is triggered for |
| `--branch_filter` &lt;string&gt; | branch filter |
| `--authorization_header` &lt;string&gt; | authorization header |
| `--active` | Determines if notifications are sent when the webhook is triggered |
| `--json`, `-j` | output raw JSON data |


### x tea repo hook edit

Edit repo webhook configure


- **Usage**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Requtest content_type |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | The URL to which the payloads will be delivered |
| `--events` &lt;events(separator ,)&gt; | events the hook is triggered for |
| `--branch_filter` &lt;string&gt; | branch filter |
| `--authorization_header` &lt;string&gt; | authorization header |
| `--active` | Determines if notifications are sent when the webhook is triggered |
| `--json`, `-j` | output raw JSON data |


### x tea repo hook info

Show repo webhook detailed information


- **Usage**:

```sh
x tea repo hook info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


### x tea repo hook rm

Remove repo webhook


- **Usage**:

```sh
x tea repo hook rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


### x tea repo release

repo release management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | List repo release |
| [x tea repo release create](#x-tea-repo-release-create) | Create repo release |
| [x tea repo release rm](#x-tea-repo-release-rm) | Remove repo release |
| [x tea repo release edit](#x-tea-repo-release-edit) | Update release information |
| [x tea repo release info](#x-tea-repo-release-info) | Show detailed information of repo |
| [x tea repo release latest](#x-tea-repo-release-latest) | Show latest release |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | repo release attachment management |


### x tea repo release ls

List repo release


- **Examples**:

List all released versions of x-cmd

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x tea repo release ls
```

### x tea repo release create

Create repo release


- **Usage**:

```sh
x tea repo release create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--tag` &lt;tag_name&gt; | Please provide tag name |
| `--name` &lt;release_name&gt; | Release name |
| `--body` &lt;release_desc&gt; | Release Description |
| `--target_commitish` &lt;target_commitish&gt; | Release branch |
| `--draft` | Whether is an draft |
| `--prerelease` | Whether is an prerelease version |
| `--json`, `-j` | output raw JSON data |


### x tea repo release rm

Remove repo release


- **Usage**:

```sh
x tea repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x tea repo release edit

Update release information


- **Usage**:

```sh
x tea repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x tea repo release info

Show detailed information of repo


- **Usage**:

```sh
x tea repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x tea repo release latest

Show latest release


- **Usage**:

```sh
x tea repo release latest
```

### x tea repo release attachment

repo release attachment management


- **Examples**:

List &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | List repo release attachments |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | Get a repo release attachment information |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | Upload a repo release attachment |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | Edit repo release attachment information |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | Delete repo release attachment |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | Download the specified repository attachment resources |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | Download all attachment resources for the specified release |


### x tea repo release attachment ls

List repo release attachments


- **Usage**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

Get a repo release attachment information


- **Usage**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x tea repo release attachment upload

Upload a repo release attachment


- **Usage**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target upload attachment file path, stdin '-' |


### x tea repo release attachment edit

Edit repo release attachment information


- **Usage**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x tea repo release attachment rm

Delete repo release attachment


- **Usage**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x tea repo release attachment download

Download the specified repository attachment resources


- **Usage**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x tea repo release attachment downloadall

Download all attachment resources for the specified release


- **Usage**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |
