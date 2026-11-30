---
url: /mod/gt/repo-pr.md
---
# x gt repo pr

repo pull request management

## Examples

List &lt;owner/repo&gt; state is open PR

```sh
x gt repo pr ls --repo <owner/repo>
```

pass review, pass test, Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | Setup repo review and tester repo configure |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | List pull requests |
| [x gt repo pr create](#x-gt-repo-pr-create) | Create pull request |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | Edit pull request |
| [x gt repo pr info](#x-gt-repo-pr-info) | Show pull request info |
| [x gt repo pr log](#x-gt-repo-pr-log) | List pull request log |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | List pull request commit message |
| [x gt repo pr web](#x-gt-repo-pr-web) | Open pull request in browser |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | Merge pull request |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | repo pull request assigner management |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | repo pull request tester management |


### x gt repo pr set

Setup repo review and tester repo configure


- **Examples**:

Setting x-foo and x-bar as assignees and testers for &lt;owner/repo&gt; repo

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Usage**:

```sh
x gt repo pr set [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | assignees username list |
| `--testers` &lt;userlist(separator ,)&gt; | testers usrename list |
| `--assignees_number` &lt;num&gt; | number of reviewers |
| `--testers_number` &lt;num&gt; | number of tester |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr ls

List pull requests


- **Usage**:

```sh
x gt repo pr ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | pull request state |
| `--head` &lt;branch&gt; | source branch |
| `--base` &lt;branch&gt; | target branch |
| `--since` &lt;ISO 8601&gt; | since update date |
| `--sort` &lt;created,updated...&gt; | sort way |
| `--direction` &lt;desc,asc&gt; | sort direction |
| `--milestone_number` &lt;id&gt; | milestone id |
| `--labels` &lt;labels(separator ,)&gt; | filter by labels |
| `--page` &lt;num&gt; | target page |
| `--per_page` &lt;num&gt; | per_page data number |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr create

Create pull request


- **Usage**:

```sh
x gt repo pr create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | pull request title |
| `--head` &lt;branch&gt; | source branch |
| `--base` &lt;branch&gt; | target branch |
| `--body` &lt;content&gt; | pull request content |
| `--milestone_number` &lt;id&gt; | milestone id |
| `--labels` &lt;labels(separator ,)&gt; | labels |
| `--issue` &lt;issue_id&gt; | related issue id |
| `--assignees` &lt;userlist(separator ,)&gt; | assignees username list |
| `--testers` &lt;userlist(separator ,)&gt; | testers usrename list |
| `--assignees_number` &lt;num&gt; | number of reviewers |
| `--testers_number` &lt;num&gt; | number of tester |
| `--close_related_issue` | close related issue after merge |
| `--prune_source_branch` | delete source branch after merge |
| `--draft` | set pr as draft |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr edit

Edit pull request


- **Usage**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | pr state |
| `--title` &lt;title&gt; | pull request title |
| `--body` &lt;content&gt; | pull request content |
| `--milestone_number` &lt;id&gt; | milestone id |
| `--labels` &lt;labels(separator ,)&gt; | labels |
| `--assignees_number` &lt;num&gt; | number of reviewers |
| `--testers_number` &lt;num&gt; | number of tester |
| `--draft` | set pr as draft |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr info

Show pull request info


- **Usage**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr log

List pull request log


- **Usage**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--sort` &lt;desc,asc...&gt; | sort way |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr commit

List pull request commit message


- **Usage**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | output raw JSON data |
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt repo pr web

Open pull request in browser


- **Usage**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gt repo pr merge

Merge pull request


- **Usage**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | merge method |
| `--title` &lt;merge_title&gt; | merge title |
| `--description` &lt;desc&gt; | merge description |
| `--prune_source_branch` | delete source branch |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr assign

repo pull request assigner management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | Add assigneer |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | Remove assignee |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | Reset  assignee |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | Handle assignee pass |


### x gt repo pr assign add

Add assigneer


- **Usage**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | assignees username list |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr assign rm

Remove assignee


- **Usage**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | assignees username list |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr assign reset

Reset  assignee


- **Usage**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--reset_all` | reset all assigner |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr assign review

Handle assignee pass


- **Usage**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--force` | force |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr tester

repo pull request tester management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | Add tester |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | Remove tester |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | Reset  tester |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | Handle test pass |


### x gt repo pr tester add

Add tester


- **Usage**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | testers username list |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr tester rm

Remove tester


- **Usage**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | testers username list |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr tester reset

Reset  tester


- **Usage**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--reset_all` | reset all tester |
| `--json`, `-j` | output raw JSON data |


### x gt repo pr tester test

Handle test pass


- **Usage**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--force` | force |
| `--json`, `-j` | output raw JSON data |
