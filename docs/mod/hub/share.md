---
url: /mod/hub/share.md
---
# x hub share

Manage share links for cloud files (default create).

When the file name ends with .zip, the backend auto-extracts it into a multi-file share; otherwise a single-file share is created.

## Examples

Create a permanent share link for cloud file me:demo/example.txt

```sh
x hub share demo/example.txt
```

Create a 1-hour share link for cloud file me:demo/example.txt

```sh
x hub share --expires 3600 demo/example.txt
```

Create a password-protected share link for cloud file me:demo/example.txt

```sh
x hub share --password <password> demo/example.txt
```

Direct-upload local file ./local.txt to create a share (does not enter the cloud file library)

```sh
x hub share --file ./local.txt
```

Direct-upload a local image with album/photo.jpg as the URL display path

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

Create a multi-file share link for a cloud zip file (backend auto-extracts by .zip suffix)

```sh
x hub share <path/to/archive.zip>
```

Direct-upload local site.zip and auto-extract it to create a multi-file share link

```sh
x hub share --file ./site.zip
```

Direct-upload a zip, set main.html as the entry, and force-overwrite an existing folder with the same name

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Usage

```sh
x hub share [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Cloud file path (reference mode) |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | List all share links |
| [x hub share rm](#x-hub-share-rm) | Delete a share link |
| [x hub share update](#x-hub-share-update) | Update share link settings |


### x hub share ls

List all share links


- **Examples**:

List all share links

```sh
x hub share ls
```

List all share links in JSON format

```sh
x hub share ls --json
```

List share links under the specified space

```sh
x hub share ls --space <name>
```

- **Usage**:

```sh
x hub share ls
```

### x hub share rm

Delete a share link


- **Examples**:

Delete share link &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **Usage**:

```sh
x hub share rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | File ID |


### x hub share update

Update share link settings


- **Examples**:

Set share link &lt;fileId&gt; to require login

```sh
x hub share update --require-login <fileId>
```

Reset share link &lt;fileId&gt; expiration to 1 hour

```sh
x hub share update --expires 3600 <fileId>
```

Set access password for share link &lt;fileId&gt;

```sh
x hub share update --password <password> <fileId>
```

Remove access password for share link &lt;fileId&gt;

```sh
x hub share update --remove-password <fileId>
```

- **Usage**:

```sh
x hub share update <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | File ID |
