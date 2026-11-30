---
url: /mod/gh/repo-release.md
---
# x gh repo release

repo release management

## Examples

List all released versions of x-cmd/x-cmd repository

```sh
x gh repo release ls -r x-cmd/x-cmd
```

Create release for the v0.0.1 tag

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | List repo release |
| [x gh repo release create](#x-gh-repo-release-create) | Create repo release |
| [x gh repo release edit](#x-gh-repo-release-edit) | Update release information |
| [x gh repo release info](#x-gh-repo-release-info) | Show detailed information of repo |
| [x gh repo release latest](#x-gh-repo-release-latest) | Show latest release |
| [x gh repo release rm](#x-gh-repo-release-rm) | Remove repo release |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | repo release attachment management |


### x gh repo release ls

List repo release


- **Examples**:

List all released versions of x-cmd/x-cmd repository

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo release ls
```

### x gh repo release create

Create repo release


- **Examples**:

Create release for the v0.0.1 tag

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Create release name as v1.1.0 release desc as '# v1.1.0' to main branch on x-cmd/x-cmd

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Usage**:

```sh
x gh repo release create
```

### x gh repo release edit

Update release information


- **Examples**:

Edit the release with ID &lt;release_id&gt; as the pre-release version

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Usage**:

```sh
x gh repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID (obtain by `x gh repo release ls`) |


### x gh repo release info

Show detailed information of repo


- **Examples**:

Show the information for the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gh repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID (obtain by `x gh repo release ls`) |


### x gh repo release latest

Show latest release


- **Examples**:

Show latest release for the x-cmd/x-cmd

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo release latest
```

### x gh repo release rm

Remove repo release


- **Examples**:

Remove the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gh repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID (obtain by `x gh repo release ls`) |


### x gh repo release attachment

repo release attachment management


- **Examples**:

List all the attachment resources in the release with ID &lt;releaese_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Download all attachments from the release with ID &lt;release_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | List repo release attachments |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | Get a repo release attachment information |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | Upload a repo release attachment |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | Edit repo release attachment information |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | Delete repo release attachment |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | Download the specified repository attachment resources |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | Download all attachment resources for the specified release |


### x gh repo release attachment ls

List repo release attachments


- **Examples**:

List all the attachment resources in the release with ID &lt;releaese_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

Get a repo release attachment information


- **Examples**:

Show the information of the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID (obtain by `x gh repo release attachment ls`) |


### x gh repo release attachment upload

Upload a repo release attachment


- **Examples**:

Upload &lt;file_path&gt; file as &lt;releaese_id&gt; release attachments on &lt;owner/repo&gt; repo

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Usage**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target upload attachment file path, stdin '-' |


### x gh repo release attachment edit

Edit repo release attachment information


- **Examples**:

Rename the attachments in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID (obtain by `x gh repo release attachment ls`) |


### x gh repo release attachment rm

Delete repo release attachment


- **Examples**:

Remove the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID (obtain by `x gh repo release attachment ls`) |


### x gh repo release attachment download

Download the specified repository attachment resources


- **Examples**:

Download the attachment resource with ID &lt;attachment_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Attachment ID (obtain by `x gh repo release attachment ls`) |


### x gh repo release attachment downloadall

Download all attachment resources for the specified release


- **Examples**:

Download all attachments from the release with ID &lt;release_id&gt; in the &lt;owner/repo&gt; repository

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID |
