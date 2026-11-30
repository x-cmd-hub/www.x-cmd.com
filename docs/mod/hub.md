---
url: /mod/hub.md
---
# x hub

`hub` is a script management tool powered by the x-cmd cloud service, designed to help users build a personal cloud space for scripts.

It enables secure, encrypted storage of scripts in the cloud, making them easy to access, execute, and share across devices.


::: tip
AI agents can run `x hub login` directly to get a login URL, then send the URL to the user to authorize in their browser
:::

::: tip
An x-cmd hub account is required to use the hub module. Login via GitHub or WeChat is supported.
:::


## Examples

Login to Hub account, AI agents can run this directly and send the URL output to the user for authorization

```sh
x hub login
```

Upload local file example.txt to cloud me:example.txt, and set it as a public file

```sh
x hub file put --public example.txt
```

Search the knowledge base for answers to a question.

```sh
x hub rag ask "x-cmd 如何使用"
```

Upload a local file to the cloud

```sh
x hub file put <local_path> <remote_path>
```

Download a file from the cloud

```sh
x hub file get <remote_path>
```

List files under the specified cloud directory, defaults to root

```sh
x hub file ls [<path>]
```

View cloud file contents

```sh
x hub file cat [<username>:]<path>
```

Create a file share link

```sh
x hub share <remote_path>
```

Search the knowledge base for a question

```sh
x hub rag ask <question>
```

Upload a file to personal knowledge base

```sh
x hub rag upload <file>
```

Cloud compile a script into binary

```sh
x hub cc <file>
```

View account info and storage usage

```sh
x hub info
```

Make a file public

```sh
x hub access set --public <path>
```

List all available Skill templates

```sh
x hub site skill ls
```

Create an AI site using a Skill template

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## Introduction



The hub module helps users easily manage file cloud hosting through the x-cmd cloud service, and with the x command of x-cmd, it is possible to run cloud scripts.


- Double file encryption to protect user privacy, even data cannot be accessed by the server.
- Posix file operations make it easy for users familiar with commands such as `ls/cat` to get started.
- File sharing support, users can share cloud files with others.



## Common Functions - Cloud File Management and Sharing



The hub refers to the posix file management design to implement file management functionality.


1. **Posix-like file operations**: Inheriting posix commands such as `ls/cat/rm`, users can manage cloud files through these commands, making it similar to managing local files.
2. **File upload and download**: Users can upload and download cloud files using the `put/download` command. The `eput` function is also provided to enable encrypted file uploads.
3. **More secure file sharing**: Files are transmitted in encrypted form throughout the process, and are decrypted by the client side after downloading. (Only for files uploaded with encryption)
4. **Link files**: Unique link syntax that does not require uploading files to the x-cmd cloud server. The x-cmd server only records the URL of the user's file in the cloud. When the file needs to be executed, the hub will automatically download the corresponding file based on the URL and then execute it.



## Ensuring User Information Security



In `x hub`, information security mainly involves key management and file security:


1. **File Security**: When using the `eput` function, x-cmd uses end-to-end encryption technology to encrypt user files before uploading them to the cloud. x-cmd will not receive any plaintext files about the user on the cloud.
2. **Key Management**: During the end-to-end encryption process, x-cmd generates a pair of key pairs on the client side and encrypts them before uploading to the cloud. When users change devices, they can directly obtain the encrypted key pair from the x-cmd cloud and use it after decrypting it with a password entered locally.



> When using the `eput` function for the first time, x-cmd will guide the user to enter a password to protect the user's key. After changing devices, users do not need to worry about the transmission of the original key. They can continue to manage x-cmd cloud files by entering the set password.



PS. However, please note that if you forget the password for the private key and also lose the plaintext private key file, then your files cannot be decrypted. So try to remember your password as much as possible.



## x-cmd Account Management and Username Mechanism



The hub can also be used to manage x-cmd account information. x-cmd supports logging in using GitHub and WeChat. We will automatically create an account for you when you first log in. After logging in, you can use the hub cloud file management functionality.



The hub also has a corresponding username mechanism. You can view your username using `account`. The default username is `u-<user id>`. If you want to change your username, you can do so using `account rename`. The username prefix is fixed as `u-`.



For the current user, x-cmd allows using `me` as a substitute for the username. For example, `file cat me:example.txt` allows you to view the contents of the cloud file example.txt stored in x-cmd.



## Integration with x-cmd



The hub is closely integrated with x-cmd. Users can run cloud files by using the `<username|alias>:<file path>` format with the `x` command. For example, `x me:example.sh` can run the cloud file example.sh.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub file](/mod/hub/file.md) | File management — upload, download, and view cloud files |
| [x hub share](/mod/hub/share.md) | Manage share links for cloud files (default create).

When the file name ends with .zip, the backend auto-extracts it into a multi-file share; otherwise a single-file share is created. |
| [x hub rag](/mod/hub/rag.md) | RAG knowledge base — search, upload, and manage personal knowledge documents |
| [x hub ai](/mod/hub/ai.md) | AI chat and agent services |
| [x hub cc](/mod/hub/cc.md) | Cloud compile scripts into binaries (supports Go, Gop, Zig), downloads to current directory by default |
| [x hub login](/mod/hub/login.md) | Login/register account |
| [x hub account](/mod/hub/account.md) | Account management — view info, rename, bind, upgrade plan |
| [x hub access](/mod/hub/access.md) | Access control — set files as public or grant access to specific users |
| [x hub org](/mod/hub/org.md) | Organization management — create/delete organizations, manage members |
| [x hub keypair](/mod/hub/keypair.md) | Key management — generate, upload, download encryption key pairs |
| [x hub site](/mod/hub/site.md) | AI Site — query Skill templates, create and manage AI-generated web pages |
| [x hub logout](/mod/hub/logout.md) | Logout account, clear local token and keys |
| [x hub info](/mod/hub/info.md) | View account info (name, region, email, plan, storage usage) |
| [x hub bind](/mod/hub/bind.md) | Bind email for notifications and email login |
| [x hub _advise](/mod/hub/_advise.md) | Completion-only command, no effect when called directly |
