---
url: /mod/gl/repo-release.md
---
# x gl repo release

repo release management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | List repo release |
| [x gl repo release create](#x-gl-repo-release-create) | Create repo release |
| [x gl repo release info](#x-gl-repo-release-info) | Show detailed information of repo |
| [x gl repo release edit](#x-gl-repo-release-edit) | Edit release information |
| [x gl repo release rm](#x-gl-repo-release-rm) | Remove the repo release |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | release attachment management |


### x gl repo release ls

List repo release


- **Usage**:

```sh
x gl repo release ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo release create

Create repo release


- **Examples**:

The tag where the &lt;owner/repo&gt; repo release is created from v1.0.0

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **Usage**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The tag where the release is created from |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--ref` | It can be a commit SHA, another tag name, or a branch name |
| `--name` &lt;relese_name&gt; | The release name (default tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | The release description |
| `--milestones` &lt;str&gt; | The title of each milestone the release is associated with |
| `--assets_links` &lt;JSON str (stdin -)&gt; | An assets links json object of preset assets links. |
| `--released_at` &lt;ISO 8601&gt; | The date when the release is/was ready (default the current time) |
| `--json`, `-j` | output raw JSON data |


### x gl repo release info

Show detailed information of repo


- **Usage**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The Git tag the release is associated with |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--include_html_description` | If true, a response includes HTML rendered Markdown of the release description |
| `--json`, `-j` | output raw JSON data |


### x gl repo release edit

Edit release information


- **Usage**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The Git tag the release is associated with |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--name` | The release name |
| `--description` | The description of the release. You can use Markdown |
| `--milestones` | The title of each milestone to associate with the release |
| `--released_at` | The date when the release is/was ready |
| `--json`, `-j` | output raw JSON data |


### x gl repo release rm

Remove the repo release


- **Usage**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The Git tag the release is associated with |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignore remove prompt interception |


### x gl repo release attachment

release attachment management


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | List repo release attachment links |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | Show detailed information of release attachment |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | Create repo release link |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | Edit repo release attachment link information |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | Remove repo release attachment link |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | Upload file as asset and create release asset link |


### x gl repo release attachment ls

List repo release attachment links


- **Usage**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | The Git tag the release is associated with |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo release attachment info

Show detailed information of release attachment


- **Usage**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The ID of the link |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | The Git tag the release is associated with |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--json`, `-j` | output raw JSON data |


### x gl repo release attachment create

Create repo release link


- **Usage**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | The Git tag the release is associated with |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--name` | The name of the link. Link names must be unique in the release |
| `--url` | The URL of the link |
| `--filepath` | Optional path for a direct asset link |
| `--link_type` | The type of the link |
| `--json`, `-j` | output raw JSON data |


### x gl repo release attachment edit

Edit repo release attachment link information


- **Usage**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The ID of the link |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--tag_name` | The Git tag the release is associated with |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--name` | The name of the link. Link names must be unique in the release |
| `--url` | The URL of the link |
| `--filepath` | Optional path for a direct asset link |
| `--link_type` | The type of the link |
| `--json`, `-j` | output raw JSON data |


### x gl repo release attachment rm

Remove repo release attachment link


- **Usage**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The ID of the link |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--tag_name` | The Git tag the release is associated with |
| `--yes`, `-y` | Ignore remove prompt interception |


### x gl repo release attachment upload

Upload file as asset and create release asset link


- **Examples**:

Upload &lt;file_path&gt; file as &lt;owner/repo&gt; repo &lt;tag&gt; release tag attachment

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **Usage**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target upload attachment file path (stdin -) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; or .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | The Git tag the release is associated with |
| `--name` &lt;link_name&gt; | The name of the attachment link (default: filename) |
| `--filepath` &lt;path&gt; | Optional path for a direct asset link. (default: /filename) |
| `--link_type` &lt;type&gt; | The type of the link |
