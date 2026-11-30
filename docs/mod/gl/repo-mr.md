---
url: /mod/gl/repo-mr.md
---
# x gl repo mr

repo merge requests management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | List repo merge requests |
| [x gl repo mr create](#x-gl-repo-mr-create) | Create repo merge requests |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | Edit repo merge requests |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | Merge repo merge requests |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | Remove repo merge requests |
| [x gl repo mr info](#x-gl-repo-mr-info) | Get repo merge requests information |


### x gl repo mr ls

List repo merge requests


- **Usage**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

Create repo merge requests


- **Examples**:

In the &lt;owner/repo&gt; repo,Create merge request titled &lt;title&gt; from &lt;source_branch&gt; branch to &lt;target_branch&gt; branch

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Usage**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

Edit repo merge requests


- **Examples**:

edit the title of the merge request id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Usage**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | merge request id |


### x gl repo mr merge

Merge repo merge requests


- **Examples**:

Merge the merge request with id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo mr|pr merge <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | merge request id |


### x gl repo mr rm

Remove repo merge requests


- **Examples**:

Remove the merge request with id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo mr|pr rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | merge request id |


### x gl repo mr info

Get repo merge requests information


- **Examples**:

Get the merge request information with id 16533 in the &lt;owner/repo&gt; repo

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Usage**:

```sh
x gl repo mr|pr info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | merge request id |
