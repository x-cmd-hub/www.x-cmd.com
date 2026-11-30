---
url: /mod/claw/feishu.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> feishu

Feishu message query tools

## Examples

Scenario: Send a text message to the Feishu chat with chatid mychatid

```sh
x claw feishu send --chatid mychatid --text 'hello'
```

Scenario: Batch review messages line 100-200 for chatid mychatid

```sh
x claw feishu get-msg mychatid 100:200
```

Scenario: After processing 100 messages, update read offset for this chatid

```sh
x claw feishu update-offset mychatid 100
```

Scenario: Get unread count for chatid to decide whether to spawn an Agent

```sh
x claw feishu unread-count mychatid
```

Scenario: Conditional read — fetch messages only when unread detected (has-unread uses exit code 0/1)

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw feishu get-msg](#x-claw-feishu-get-msg) | Get messages by line range |
| [x claw feishu unread-count](#x-claw-feishu-unread-count) | Show unread message count (outputs number to stdout) |
| [x claw feishu recent-msg](#x-claw-feishu-recent-msg) | Show all recent unread messages |
| [x claw feishu has-unread](#x-claw-feishu-has-unread) | Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts. |
| [x claw feishu send](#x-claw-feishu-send) | Send text/image/file messages |
| [x claw feishu update-offset](#x-claw-feishu-update-offset) | Update the read offset to the specified line number, marking messages up to that line as read |


### x claw feishu get-msg

Get messages by line range


- **Usage**:

```sh
x claw feishu get-msg <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Feishu chatid |
| `#2` | Line range (e.g. 100:200) or start line |
| `#3` | End line number (optional, used with start line) |


### x claw feishu unread-count

Show unread message count (outputs number to stdout)


- **Usage**:

```sh
x claw feishu unread-count <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Feishu chatid |


### x claw feishu recent-msg

Show all recent unread messages


- **Usage**:

```sh
x claw feishu recent-msg <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Feishu chatid |


### x claw feishu has-unread

Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts.


- **Examples**:

Scenario: Poll and read only when unread exists, avoiding empty runs

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

- **Usage**:

```sh
x claw feishu has-unread <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Feishu chatid |


### x claw feishu send

Send text/image/file messages


- **Examples**:

Send a text message to the specified chat

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

Send an image message to the specified chat

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

Send a file to the specified chat

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x claw feishu send --text](#x-claw-feishu-send-text) | Send a text message to the specified chat |
| [x claw feishu send --image](#x-claw-feishu-send-image) | Send an image message to the specified chat |
| [x claw feishu send --file](#x-claw-feishu-send-file) | Send a file to the specified chat |


### x claw feishu send --text

Send a text message to the specified chat


- **Examples**:

Send a text message to the specified chat

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

- **Usage**:

```sh
x claw feishu send --text [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Text message content |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu chatid |


### x claw feishu send --image

Send an image message to the specified chat


- **Examples**:

Send an image message to the specified chat

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

- **Usage**:

```sh
x claw feishu send --image [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the image file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu chatid |


### x claw feishu send --file

Send a file to the specified chat


- **Examples**:

Send a file to the specified chat

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Usage**:

```sh
x claw feishu send --file [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu chatid |


### x claw feishu update-offset

Update the read offset to the specified line number, marking messages up to that line as read


- **Examples**:

Scenario: Mark first 100 messages for chatid as read; start from 101 next time

```sh
x claw feishu update-offset mychatid 100
```

- **Usage**:

```sh
x claw feishu update-offset <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Feishu chatid |
| `#2` | The line number to update the offset to |
