---
url: /mod/fjo/repo.md
---
# x fjo repo

repository management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | Interactive UI show repo by owner |
| [x fjo repo ll](#x-fjo-repo-ll) | Interactive UI show repo by owner |
| [x fjo repo info](#x-fjo-repo-info) | Show information of repo |
| [x fjo repo cl](#x-fjo-repo-cl) | clone repo |
| [x fjo repo create](#x-fjo-repo-create) | Create repo |
| [x fjo repo edit](#x-fjo-repo-edit) | Edit repo configure |
| [x fjo repo tag](#x-fjo-repo-tag) | List repo tag list |
| [x fjo repo team](#x-fjo-repo-team) | repo team management |
| [x fjo repo rm](#x-fjo-repo-rm) | Remove repo |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | repo collaborator management |
| [x fjo repo branch](#x-fjo-repo-branch) | repo branch management |
| [x fjo repo pr](#x-fjo-repo-pr) | repo pull request management |
| [x fjo repo hook](#x-fjo-repo-hook) | repo webhooks management |
| [x fjo repo release](#x-fjo-repo-release) | repo release management |


### x fjo repo ls

Interactive UI show repo by owner



`x fjo repo ls` is multi-command merge sugar to conveniently use
* `x fjo user repo ls`
* `x fjo org repo ls`



If you need more control options, Please use them


- **Examples**:

Output as list current user repos

```sh
x fjo repo ls
```

List the organization's repos using an interactive UI

```sh
x fjo repo ls <org_path>
```

- **Usage**:

```sh
x fjo repo ls
```

### x fjo repo ll

Interactive UI show repo by owner


- **Usage**:

```sh
x fjo repo ll
```

### x fjo repo info

Show information of repo


- **Usage**:

```sh
x fjo repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo cl

clone repo


- **Usage**:

```sh
x fjo repo cl|clone <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

Create repo



`x fjo repo create` is multi-command merge sugar to conveniently use
* `x fjo user repo create`
* `x fjo org repo create`

If you need more control options or using in script, Please use them


- **Examples**:

Create a public repository called x-cmd

```sh
x fjo repo create --access public x-cmd
```

- **Usage**:

```sh
x fjo repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

Edit repo configure


- **Examples**:

Change the x-cmd repository to a private repository

```sh
x fjo repo edit --access private user/x-cmd
```

Rename the repository "x-cmd" to "myrepo"

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **Usage**:

```sh
x fjo repo edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo tag

List repo tag list


- **Usage**:

```sh
x fjo repo tag
```

### x fjo repo team

repo team management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | List repo team list |
| [x fjo repo team add](#x-fjo-repo-team-add) | Add team to a repository |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | Delete team from a repository |


### x fjo repo team ls

List repo team list


- **Usage**:

```sh
x fjo repo team ls
```

### x fjo repo team add

Add team to a repository


- **Examples**:

Add team to &lt;repo&gt; repository

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **Usage**:

```sh
x fjo repo team add
```

### x fjo repo team rm

Delete team from a repository


- **Examples**:

Add &lt;repo&gt; exist repository to team

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **Usage**:

```sh
x fjo repo team rm
```

### x fjo repo rm

Remove repo


- **Usage**:

```sh
x fjo repo rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo collaborator

repo collaborator management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | Interactive UI show repo collaborator |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | Termial table show repo collaborator |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | Add repo collaborator |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | Edit repo collaborator role |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | Remove repo collaborator |


### x fjo repo collaborator ls

Interactive UI show repo collaborator


- **Examples**:

List &lt;owner&gt;/&lt;repo&gt; repo collaborator with interactive UI

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **Usage**:

```sh
x fjo repo collaborator|c ls [FLAGS]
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


### x fjo repo collaborator ll

Termial table show repo collaborator


- **Examples**:

List &lt;owner&gt;/&lt;repo&gt; repo collaborator with Termial table

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **Usage**:

```sh
x fjo repo collaborator|c ll [FLAGS]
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


### x fjo repo collaborator add

Add repo collaborator


- **Examples**:

Add &lt;user&gt; collaborator to &lt;org&gt;/&lt;repo&gt;. And the permission is push

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x fjo repo collaborator edit

Edit repo collaborator role


- **Usage**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |


### x fjo repo collaborator rm

Remove repo collaborator


- **Usage**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | user login path |
| `#n` |  |


### x fjo repo branch

repo branch management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | Interactive UI show repo branch |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | Termial table shows repo branch |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | Show the branch detail info |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | Create repo branch |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | Setup repo default branch |


### x fjo repo branch ls

Interactive UI show repo branch


- **Examples**:

Using an interactive UI, list all branches of the x-cmd/x-cmd repository

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

Termial table shows repo branch


- **Examples**:

Using an termianl table, list all branches of the x-cmd/x-cmd repository

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **Usage**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

Show the branch detail info


- **Examples**:

List the details of the main branch in the x-cmd/x-cmd repository

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **Usage**:

```sh
x fjo repo branch info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x fjo repo branch create

Create repo branch


- **Usage**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

Setup repo default branch


- **Usage**:

```sh
x fjo repo branch default <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


### x fjo repo pr

repo pull request management


- **Examples**:

List state is open pull requests

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | List pull requests |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | Create pull request |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | Edit pull request |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | Show pull request info |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | Merge pull request |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | Use browser to open the pull request |


### x fjo repo pr ls

List pull requests


- **Examples**:

List state is open pull requests

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Usage**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

Create pull request


- **Examples**:

Created an pull request in the x-cmd/x-cmd repository with the title "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Usage**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

Edit pull request


- **Usage**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

Show pull request info


- **Usage**:

```sh
x fjo repo pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x fjo repo pr merge

Merge pull request


- **Examples**:

Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Usage**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

Use browser to open the pull request


- **Usage**:

```sh
x fjo repo pr view <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x fjo repo hook

repo webhooks management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | List repo webhook |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | Create repo webhook |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | Edit repo webhook configure |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | Show repo webhook detailed information |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | Remove repo webhook |


### x fjo repo hook ls

List repo webhook


- **Usage**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

Create repo webhook


- **Usage**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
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


### x fjo repo hook edit

Edit repo webhook configure


- **Usage**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo hook info

Show repo webhook detailed information


- **Usage**:

```sh
x fjo repo hook info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


### x fjo repo hook rm

Remove repo webhook


- **Usage**:

```sh
x fjo repo hook rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webhooks ID |


### x fjo repo release

repo release management


- **Examples**:

List all released versions of x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

Create release for the v0.0.1 tag in the x-cmd/x-cmd repository

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | List repo release |
| [x fjo repo release create](#x-fjo-repo-release-create) | Create repo release |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | Remove repo release |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | Update release information |
| [x fjo repo release info](#x-fjo-repo-release-info) | Show detailed information of repo |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | Show latest release |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | repo release attachment management |


### x fjo repo release ls

List repo release


- **Examples**:

List all released versions of x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x fjo repo release ls
```

### x fjo repo release create

Create repo release


- **Examples**:

Create release for the v0.0.1 tag

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Create release name as v1.1.0 release desc as '# v1.1.0' to main branch on x-cmd/x-cmd

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Usage**:

```sh
x fjo repo release create [FLAGS]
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


### x fjo repo release rm

Remove repo release


- **Examples**:

Remove the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x fjo repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x fjo repo release edit

Update release information


- **Examples**:

Edit the release with ID &lt;release_id&gt; as the pre-release version

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Usage**:

```sh
x fjo repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x fjo repo release info

Show detailed information of repo


- **Examples**:

Show the information for the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x fjo repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |


### x fjo repo release latest

Show latest release


- **Examples**:

Show latest release for the x-cmd/x-cmd

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **Usage**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

repo release attachment management


- **Examples**:

List all the attachment resources in the release with ID &lt;releaese_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Download all attachments from the release with ID &lt;release_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | List repo release attachments |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | Get a repo release attachment information |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | Upload a repo release attachment |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | Edit repo release attachment information |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | Delete repo release attachment |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | Download the specified repository attachment resources |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | Download all attachment resources for the specified release |


### x fjo repo release attachment ls

List repo release attachments


- **Examples**:

List all the attachment resources in the release with ID &lt;releaese_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Usage**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

Get a repo release attachment information


- **Examples**:

Show the information of the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Usage**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x fjo repo release attachment upload

Upload a repo release attachment


- **Examples**:

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Usage**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target upload attachment file path, stdin '-' |


### x fjo repo release attachment edit

Edit repo release attachment information


- **Examples**:

Rename the attachments in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Usage**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x fjo repo release attachment rm

Delete repo release attachment


- **Examples**:

Remove the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Usage**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x fjo repo release attachment download

Download the specified repository attachment resources


- **Examples**:

Download the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Usage**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID |


### x fjo repo release attachment downloadall

Download all attachment resources for the specified release


- **Examples**:

Download all attachments from the release with ID &lt;release_id&gt; in the &lt;owner/repo&gt; repository

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Usage**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |
