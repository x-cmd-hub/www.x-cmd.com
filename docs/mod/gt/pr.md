---
url: /mod/gt/pr.md
---
# x gt pr

pull request management

## Examples

List &lt;owner/repo&gt; state is open PR

```sh
x gt pr ls --repo <owner/repo>
```

pass review, pass test, Squash Merge &lt;pr_number&gt; PR on &lt;owner/repo&gt;

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | Setup repo review and tester repo configure |
| [x gt pr ls](#x-gt-pr-ls) | List pull request |
| [x gt pr create](#x-gt-pr-create) | Create pull request |
| [x gt pr edit](#x-gt-pr-edit) | Edit pull request |
| [x gt pr info](#x-gt-pr-info) | Show pull request info |
| [x gt pr log](#x-gt-pr-log) | List pull request log |
| [x gt pr commit](#x-gt-pr-commit) | List pull request commit message |
| [x gt pr browse](#x-gt-pr-browse) | Open pull request in browser |
| [x gt pr merge](#x-gt-pr-merge) | Merge pull request |
| [x gt pr assign](#x-gt-pr-assign) | repo pull request assigner management |
| [x gt pr tester](#x-gt-pr-tester) | repo pull request tester management |


### x gt pr set

Setup repo review and tester repo configure


- **Examples**:

Setting x-foo and x-bar as assignees and testers for &lt;owner/repo&gt; repo

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Usage**:

```sh
x gt pr set [FLAGS]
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


### x gt pr ls

List pull request


- **Usage**:

```sh
x gt pr ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | pr state |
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
| `--csv` | output csv data |
| `--yml` | output yml data |


### x gt pr create

Create pull request


- **Usage**:

```sh
x gt pr create [FLAGS]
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
| `--squash` | use squash merge PR |
| `--json`, `-j` | output raw JSON data |


### x gt pr edit

Edit pull request


- **Usage**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | pull request state |
| `--title` &lt;title&gt; | pull request title |
| `--body` &lt;content&gt; | pull request content |
| `--milestone_number` &lt;id&gt; | milestone id |
| `--labels` &lt;labels(separator ,)&gt; | labels |
| `--assignees_number` &lt;num&gt; | number of reviewers |
| `--testers_number` &lt;num&gt; | number of tester |
| `--draft` | set pr as draft |
| `--squash` | use squash merge PR |
| `--json`, `-j` | output raw JSON data |


### x gt pr info

Show pull request info


- **Usage**:

```sh
x gt pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr log

List pull request log


- **Usage**:

```sh
x gt pr log <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr commit

List pull request commit message


- **Usage**:

```sh
x gt pr commit <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr browse

Open pull request in browser


- **Usage**:

```sh
x gt pr browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr merge

Merge pull request


- **Usage**:

```sh
x gt pr merge [FLAGS] <#1>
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


### x gt pr assign

repo pull request assigner management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | Add assigneer |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | Remove assignee |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | Reset  assignee |
| [x gt pr assign review](#x-gt-pr-assign-review) | Handle assignee pass |


### x gt pr assign add

Add assigneer


- **Usage**:

```sh
x gt pr assign add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr assign rm

Remove assignee


- **Usage**:

```sh
x gt pr assign rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr assign reset

Reset  assignee


- **Usage**:

```sh
x gt pr assign reset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr assign review

Handle assignee pass


- **Usage**:

```sh
x gt pr assign review <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr tester

repo pull request tester management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | Add tester |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | Remove tester |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | Reset  tester |
| [x gt pr tester test](#x-gt-pr-tester-test) | Handle test pass |


### x gt pr tester add

Add tester


- **Usage**:

```sh
x gt pr tester add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr tester rm

Remove tester


- **Usage**:

```sh
x gt pr tester rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr tester reset

Reset  tester


- **Usage**:

```sh
x gt pr tester reset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |


### x gt pr tester test

Handle test pass


- **Usage**:

```sh
x gt pr tester test <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | PR number |
