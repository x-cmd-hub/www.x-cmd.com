---
url: /mod/hub/file.md
---
# x hub file

File management — upload, download, and view cloud files

## Examples

List all files under the &lt;path&gt; folder of the current user in the cloud

```sh
x hub file ls <path>
```

View the contents of the &lt;path&gt; file of the &lt;username&gt; user in the cloud

```sh
x hub file cat [<username>:]<path>
```

Convert https://example.com/example.txt link to cloud file me:demo

```sh
x hub file link https://example.com/example.txt demo
```

Upload local file &lt;local path&gt; to cloud &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | List all files or directories under the specified folder of the current user in the cloud, the default is the root directory |
| [x hub file ll](#x-hub-file-ll) | List all files or directories under the specified folder of the current user's cloud, and display extended file metadata in table form. |
| [x hub file cat](#x-hub-file-cat) | View the contents of the cloud file |
| [x hub file put](#x-hub-file-put) | Upload file to the cloud, the default is private files |
| [x hub file get](#x-hub-file-get) | Download cloud files to local, by default download to the current directory |
| [x hub file link](#x-hub-file-link) | Convert a url link to a cloud file |
| [x hub file which](#x-hub-file-which) | Download and print the path from local, default cache 1 hour |
| [x hub file rm](#x-hub-file-rm) | Delete the cloud file |
| [x hub file update](#x-hub-file-update) | Updating local cache file. |


### x hub file ls

List all files or directories under the specified folder of the current user in the cloud, the default is the root directory


- **Examples**:

List all files or directories under the &lt;path&gt; folder of the current user in the cloud

```sh
x hub file ls <path>
```

Recursively list all files or directories under the &lt;path&gt; folder of the current user in the cloud, and display extended file metadata as a table

```sh
x hub file ls -R -l <path>
```

List all files or directories under the root directory of the current user in the cloud, and display extended file metadata as a table

```sh
x hub file ls -l
```

- **Usage**:

```sh
x hub file ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify the folder path |


### x hub file ll

List all files or directories under the specified folder of the current user's cloud, and display extended file metadata in table form.


- **Usage**:

```sh
x hub file ll
```

### x hub file cat

View the contents of the cloud file


- **Usage**:

```sh
x hub file cat <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | File path |


### x hub file put

Upload file to the cloud, the default is private files


- **Examples**:

Upload local file example.txt to cloud me:example.txt, and set it as a public file

```sh
x hub file put --public example.txt
```

Upload local file example.txt to cloud me:demo/example.txt

```sh
x hub file put example.txt demo/
```

Upload local file example.txt to cloud me:demo

```sh
x hub file put example.txt demo
```

- **Usage**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Local file path |
| `#2` | Cloud file path |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--force`, `-f` | Force put, even if the file already exists |
| `--public` | Set as public file |


### x hub file get

Download cloud files to local, by default download to the current directory


- **Examples**:

Download cloud file me:demo/example.txt to local example.txt, when no local file path is specified, the default is the current directory

```sh
x hub file download demo/example.txt
```

Download cloud file me:demo/example.txt to local example.txt

```sh
x hub file download demo/example.txt example.txt
```

Download cloud file me:demo/example.txt to local /tmp/example.txt, if the local file already exists, it will be overwritten

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Usage**:

```sh
x hub file get|download <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Cloud file path |
| `#2` | Local file path |


### x hub file link

Convert a url link to a cloud file


- **Examples**:

Convert https://example.com/example.txt link to cloud file me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **Usage**:

```sh
x hub file link <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Specify the url link (support http/https)<br>`http://` &#124; `https://` |
| `#2` | Specify the cloud file path |


### x hub file which

Download and print the path from local, default cache 1 hour


- **Usage**:

```sh
x hub file which <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` |  |


### x hub file rm

Delete the cloud file


- **Usage**:

```sh
x hub file rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` |  |


### x hub file update

Updating local cache file.


- **Usage**:

```sh
x hub file update <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The filename that needs to be updated. |
