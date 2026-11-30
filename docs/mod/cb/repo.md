---
url: /mod/cb/repo.md
---
# x cb repo

repository management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | Interactive UI show repo by owner |
| [x cb repo ll](#x-cb-repo-ll) | terminal table  show repo by owner |
| [x cb repo info](#x-cb-repo-info) | Show information of repo |
| [x cb repo cl](#x-cb-repo-cl) | clone repo |
| [x cb repo create](#x-cb-repo-create) | Create repo |
| [x cb repo edit](#x-cb-repo-edit) | Edit repo configure |
| [x cb repo tag](#x-cb-repo-tag) | List repo tag list |
| [x cb repo team](#x-cb-repo-team) | repo team management |
| [x cb repo rm](#x-cb-repo-rm) | Remove repo |
| [x cb repo collaborator](#x-cb-repo-collaborator) | repo collaborator management |
| [x cb repo branch](#x-cb-repo-branch) | repo branch management |
| [x cb repo pr](#x-cb-repo-pr) | repo pull request management |
| [x cb repo hook](#x-cb-repo-hook) | repo webhooks management |
| [x cb repo release](#x-cb-repo-release) | repo release management |


### x cb repo ls

Interactive UI show repo by owner



`x cb repo ls` is multi-command merge sugar to conveniently use
* `x cb user repo ls`
* `x cb org repo ls`



If you need more control options, Please use them


- **Examples**:

Output as list current user repos

```sh
x cb repo ls
```

List the organization's repos using an interactive UI

```sh
x cb repo ls <org_path>
```

- **Usage**:

```sh
x cb repo ls
```

### x cb repo ll

terminal table  show repo by owner


- **Usage**:

```sh
x cb repo ll
```

### x cb repo info

Show information of repo


- **Usage**:

```sh
x cb repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo cl

clone repo


- **Usage**:

```sh
x cb repo cl|clone <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x cb repo create

Create repo



`x cb repo create` is multi-command merge sugar to conveniently use
* `x cb user repo create`
* `x cb org repo create`

If you need more control options or using in script, Please use them


- **Examples**:

Create a public repository called x-cmd

```sh
x cb repo create --access public x-cmd
```

- **Usage**:

```sh
x cb repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

Edit repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x cb repo edit --access private user/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **Usage**:

```sh
x cb repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo tag

List repo tag list


- **Usage**:

```sh
x cb repo tag
```

### x cb repo team

repo team management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | List repo team list |
| [x cb repo team add](#x-cb-repo-team-add) | Add team to a repository |
| [x cb repo team rm](#x-cb-repo-team-rm) | Delete team from a repository |


### x cb repo team ls

List repo team list


- **Usage**:

```sh
x cb repo team ls
```

### x cb repo team add

Add team to a repository


- **Examples**:

Add team to &lt;repo&gt; repository

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **Usage**:

```sh
x cb repo team add
```

### x cb repo team rm

Delete team from a repository


- **Examples**:

Add &lt;repo&gt; exist repository to team

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **Usage**:

```sh
x cb repo team rm
```

### x cb repo rm

Remove repo


- **Usage**:

```sh
x cb repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo collaborator

repo collaborator management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | Interactive UI show repo collaborator |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | Termial table show repo collaborator |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | Add repo collaborator |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | Edit repo collaborator role |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | Remove repo collaborator |


### x cb repo collaborator ls

Interactive UI show repo collaborator


- **Examples**:

List &lt;owner&gt;/&lt;repo&gt; repo collaborator with interactive UI

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **Usage**:

```sh
x cb repo collaborator|c ls [FLAGS]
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


### x cb repo collaborator ll

Termial table show repo collaborator


- **Examples**:

List &lt;owner&gt;/&lt;repo&gt; repo collaborator with Termial table

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **Usage**:

```sh
x cb repo collaborator|c ll [FLAGS]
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


### x cb repo collaborator add

Add repo collaborator


- **Examples**:

Add &lt;user&gt; collaborator to &lt;org&gt;/&lt;repo&gt;. And the permission is push

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x cb repo collaborator edit

Edit repo collaborator role


- **Usage**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x cb repo collaborator rm

Remove repo collaborator


- **Usage**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x cb repo branch

repo branch management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | Interactive UI show repo branch |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | Termial table shows repo branch |
| [x cb repo branch info](#x-cb-repo-branch-info) | Show the branch detail info |
| [x cb repo branch create](#x-cb-repo-branch-create) | Create repo branch |
| [x cb repo branch default](#x-cb-repo-branch-default) | Setup repo default branch |


### x cb repo branch ls

Interactive UI show repo branch


- **Examples**:

Using an interactive UI, list all branches of the x-cmd/x-cmd repository

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

Termial table shows repo branch


- **Examples**:

Using an termianl table, list all branches of the x-cmd/x-cmd repository

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **Usage**:

```sh
x cb repo branch ll
```

### x cb repo branch info

Show the branch detail info


- **Examples**:

List the details of the main branch in the x-cmd/x-cmd repository

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **Usage**:

```sh
x cb repo branch info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x cb repo branch create

Create repo branch


- **Usage**:

```sh
x cb repo branch create
```

### x cb repo branch default

Setup repo default branch


- **Usage**:

```sh
x cb repo branch default <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x cb repo pr

repo pull request management


- **Examples**:

List state is open pull requests

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | List pull requests |
| [x cb repo pr create](#x-cb-repo-pr-create) | Create pull request |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | Edit pull request |
| [x cb repo pr info](#x-cb-repo-pr-info) | Show pull request info |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | Merge pull request |
| [x cb repo pr view](#x-cb-repo-pr-view) | Use browser to open the pull request |


### x cb repo pr ls

List pull requests


- **Examples**:

List state is open pull requests

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Usage**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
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


### x cb repo pr create

Create pull request


- **Examples**:

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Usage**:

```sh
x cb repo pr create [FLAGS]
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


### x cb repo pr edit

Edit pull request


- **Usage**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr info

Show pull request info


- **Usage**:

```sh
x cb repo pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x cb repo pr merge

Merge pull request


- **Examples**:

Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr view

Use browser to open the pull request


- **Usage**:

```sh
x cb repo pr view <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x cb repo hook

repo webhooks management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | List repo webhook |
| [x cb repo hook create](#x-cb-repo-hook-create) | Create repo webhook |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | Edit repo webhook configure |
| [x cb repo hook info](#x-cb-repo-hook-info) | Show repo webhook detailed information |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | Remove repo webhook |


### x cb repo hook ls

List repo webhook


- **Usage**:

```sh
x cb repo hook ls
```

### x cb repo hook create

Create repo webhook


- **Usage**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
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


### x cb repo hook edit

Edit repo webhook configure


- **Usage**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo hook info

Show repo webhook detailed information


- **Usage**:

```sh
x cb repo hook info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


### x cb repo hook rm

Remove repo webhook


- **Usage**:

```sh
x cb repo hook rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


### x cb repo release

repo release management


- **Examples**:

List all released versions of x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

Create release for the v0.0.1 tag in the x-cmd/x-cmd repository

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | List repo release |
| [x cb repo release create](#x-cb-repo-release-create) | Create repo release |
| [x cb repo release rm](#x-cb-repo-release-rm) | Remove repo release |
| [x cb repo release edit](#x-cb-repo-release-edit) | Update release information |
| [x cb repo release info](#x-cb-repo-release-info) | Show detailed information of repo |
| [x cb repo release latest](#x-cb-repo-release-latest) | Show latest release |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | repo release attachment management |


### x cb repo release ls

List repo release


- **Examples**:

List all released versions of x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x cb repo release ls
```

### x cb repo release create

Create repo release


- **Examples**:

Create release for the v0.0.1 tag

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Create release name as v1.1.0 release desc as '# v1.1.0' to main branch on x-cmd/x-cmd

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Usage**:

```sh
x cb repo release create [FLAGS]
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


### x cb repo release rm

Remove repo release


- **Examples**:

Remove the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x cb repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x cb repo release edit

Update release information


- **Examples**:

Edit the release with ID &lt;release_id&gt; as the pre-release version

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Usage**:

```sh
x cb repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x cb repo release info

Show detailed information of repo


- **Examples**:

Show the information for the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x cb repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x cb repo release latest

Show latest release


- **Examples**:

Show latest release for the x-cmd/x-cmd

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **Usage**:

```sh
x cb repo release latest
```

### x cb repo release attachment

repo release attachment management


- **Examples**:

List all the attachment resources in the release with ID &lt;releaese_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Download all attachments from the release with ID &lt;release_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | List repo release attachments |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | Get a repo release attachment information |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | Upload a repo release attachment |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | Edit repo release attachment information |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | Delete repo release attachment |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | Download the specified repository attachment resources |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | Download all attachment resources for the specified release |


### x cb repo release attachment ls

List repo release attachments


- **Examples**:

List all the attachment resources in the release with ID &lt;releaese_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Usage**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

Get a repo release attachment information


- **Examples**:

Show the information of the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Usage**:

```sh
x cb repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x cb repo release attachment upload

Upload a repo release attachment


- **Examples**:

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Usage**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target upload attachment file path, stdin '-' |


### x cb repo release attachment edit

Edit repo release attachment information


- **Examples**:

Rename the attachments in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Usage**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x cb repo release attachment rm

Delete repo release attachment


- **Examples**:

Remove the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Usage**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x cb repo release attachment download

Download the specified repository attachment resources


- **Examples**:

Download the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Usage**:

```sh
x cb repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x cb repo release attachment downloadall

Download all attachment resources for the specified release


- **Examples**:

Download all attachments from the release with ID &lt;release_id&gt; in the &lt;owner/repo&gt; repository

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Usage**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |
