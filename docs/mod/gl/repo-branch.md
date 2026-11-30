---
url: /mod/gl/repo-branch.md
---
# x gl repo branch

repo branch management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | List repo branch |
| [x gl repo branch info](#x-gl-repo-branch-info) | Get repo branch info |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | Delete repo branch |
| [x gl repo branch default](#x-gl-repo-branch-default) | Set default branch |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | protection branch management |


### x gl repo branch ls

List repo branch


- **Usage**:

```sh
x gl repo branch ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | Return list of branches containing the search string |
| `--page` | target page |
| `--per_page` | per page data number |
| `--json`, `-j` | output raw JSON data |


### x gl repo branch info

Get repo branch info


- **Usage**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo branch rm

Delete repo branch


- **Usage**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--merged` | Delete all branches that are merged into the repo default branch |


### x gl repo branch default

Set default branch


- **Usage**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo branch protection

protection branch management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | protection branch info |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | protection branch list |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | Remove branch protection |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | Set branch to protection branch |


### x gl repo branch protection info

protection branch info


- **Usage**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo branch protection ls

protection branch list


- **Usage**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--search` | Name or part of the name of protected branches to be searched for |
| `--json`, `-j` | output raw JSON data |


### x gl repo branch protection unset

Remove branch protection


- **Usage**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |


### x gl repo branch protection set

Set branch to protection branch


- **Usage**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | branch name |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--push_access_level` | Access levels allowed to push (defaults: 40) |
| `--merge_access_level` | Access levels allowed to merge (defaults: 40) |
| `--unprotect_access_level` | Access levels allowed to unprotect (defaults: 40) |
| `--allow_force_push` | Allow all users with push access to force push |
| `--json`, `-j` | output raw JSON data |
