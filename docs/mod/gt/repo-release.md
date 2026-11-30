---
url: /mod/gt/repo-release.md
---
# x gt repo release

repo release management

## Examples

List all released versions of x-cmd/x-cmd repository

```sh
x gt repo release ls -r x-cmd/x-cmd
```

Create release name as v1.1.0 release desc as '# v1.1.0' to main branch on x-cmd/x-cmd

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

Upload a file as an attachment to a release of x-cmd/x-cmd repo

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

List all attachments of a release of x-cmd/x-cmd repo

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | List repo release |
| [x gt repo release create](#x-gt-repo-release-create) | Create repo release |
| [x gt repo release info](#x-gt-repo-release-info) | Show detailed information of repo |
| [x gt repo release edit](#x-gt-repo-release-edit) | Update release information |
| [x gt repo release rm](#x-gt-repo-release-rm) | Remove repo release |
| [x gt repo release latest](#x-gt-repo-release-latest) | Show latest release |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | repo release attachment management |


### x gt repo release ls

List repo release


- **Examples**:

List all released versions of x-cmd/x-cmd repository

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gt repo release ls
```

### x gt repo release create

Create repo release


- **Examples**:

Create release name as v1.1.0 release desc as '# v1.1.0' to main branch on x-cmd/x-cmd

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Usage**:

```sh
x gt repo release create
```

### x gt repo release info

Show detailed information of repo


- **Examples**:

Show the information for the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gt repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID (obtain by `x gt repo release ls`) |


### x gt repo release edit

Update release information


- **Examples**:

Edit the release with ID &lt;release_id&gt; as the pre-release version

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Usage**:

```sh
x gt repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID (obtain by `x gt repo release ls`) |


### x gt repo release rm

Remove repo release


- **Examples**:

Remove the release with ID &lt;release_id&gt; in the x-cmd/x-cmd repository

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gt repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release ID (obtain by `x gt repo release ls`) |


### x gt repo release latest

Show latest release


- **Examples**:

Show latest release for the x-cmd/x-cmd

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gt repo release latest
```

### x gt repo release attachment

repo release attachment management


- **Examples**:

Upload &lt;file_path&gt; as an attachment to release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

List all attachments of release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Remove attachment &lt;attachment_id&gt; from release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | List release attachments |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | Get release attachment information |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | Upload file as release attachment |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | Download release attachment |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | Remove release attachment |


### x gt repo release attachment ls

List release attachments


- **Examples**:

List all attachments of release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Output the attachments list of release &lt;release_id&gt; as raw JSON

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Usage**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

Get release attachment information


- **Examples**:

Show the information of attachment &lt;attachment_id&gt; on release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Usage**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release Attachment ID (obtain by `x gt repo release attachment ls`) |


### x gt repo release attachment upload

Upload file as release attachment



::: tip
Read the file from stdin by passing `-` as &lt;file_path&gt;. The attachment name defaults to the filename of the file path argument.
:::


- **Examples**:

Upload &lt;file_path&gt; as an attachment to release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Usage**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | target upload attachment file path. Use `-` to read from stdin |


### x gt repo release attachment download

Download release attachment


- **Examples**:

Download attachment &lt;attachment_id&gt; from release &lt;release_id&gt; of x-cmd/x-cmd repo to the current directory

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

Download attachment &lt;attachment_id&gt; from release &lt;release_id&gt; of x-cmd/x-cmd repo into the ./dist directory

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Usage**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release Attachment ID (obtain by `x gt repo release attachment ls`) |


### x gt repo release attachment rm

Remove release attachment


- **Examples**:

Remove attachment &lt;attachment_id&gt; from release &lt;release_id&gt; of x-cmd/x-cmd repo

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Usage**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Release Attachment ID (obtain by `x gt repo release attachment ls`) |
