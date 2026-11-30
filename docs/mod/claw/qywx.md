---
url: /mod/claw/qywx.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> qywx

Qywx message query tools

## Examples

Scenario: Send a text message to the Qywx chat with chatid mychatid

```sh
x claw qywx send --chatid mychatid --text 'hello'
```

Scenario: Batch review messages line 100-200 for chatid mychatid

```sh
x claw qywx get-msg mychatid 100:200
```

Scenario: After processing 100 messages, update read offset for this chatid

```sh
x claw qywx update-offset mychatid 100
```

Scenario: Get unread count for chatid to decide whether to spawn an Agent

```sh
x claw qywx unread-count mychatid
```

Scenario: Conditional read — fetch messages only when unread detected (has-unread uses exit code 0/1)

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw qywx get-msg](#x-claw-qywx-get-msg) | Get messages by line range |
| [x claw qywx unread-count](#x-claw-qywx-unread-count) | Show unread message count (outputs number to stdout) |
| [x claw qywx recent-msg](#x-claw-qywx-recent-msg) | Show all recent unread messages |
| [x claw qywx has-unread](#x-claw-qywx-has-unread) | Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts. |
| [x claw qywx send](#x-claw-qywx-send) | Send text/image/file messages |
| [x claw qywx update-offset](#x-claw-qywx-update-offset) | Update the read offset to the specified line number, marking messages up to that line as read |


### x claw qywx get-msg

Get messages by line range


- **Usage**:

```sh
x claw qywx get-msg <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Qywx chatid |
| `#2` | Line range (e.g. 100:200) or start line |
| `#3` | End line number (optional, used with start line) |


### x claw qywx unread-count

Show unread message count (outputs number to stdout)


- **Usage**:

```sh
x claw qywx unread-count <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Qywx chatid |


### x claw qywx recent-msg

Show all recent unread messages


- **Usage**:

```sh
x claw qywx recent-msg <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Qywx chatid |


### x claw qywx has-unread

Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts.


- **Examples**:

Scenario: Poll and read only when unread exists, avoiding empty runs

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

- **Usage**:

```sh
x claw qywx has-unread <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Qywx chatid |


### x claw qywx send

Send text/image/file messages


- **Examples**:

Send a text message to the specified chat

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

Send an image message to the specified chat

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

Send a file to the specified chat

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x claw qywx send --text](#x-claw-qywx-send-text) | Send a text message to the specified chat |
| [x claw qywx send --image](#x-claw-qywx-send-image) | Send an image message to the specified chat |
| [x claw qywx send --file](#x-claw-qywx-send-file) | Send a file to the specified chat |


### x claw qywx send --text

Send a text message to the specified chat


- **Examples**:

Send a text message to the specified chat

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

- **Usage**:

```sh
x claw qywx send --text [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Text message content |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Qywx chatid |


### x claw qywx send --image

Send an image message to the specified chat


- **Examples**:

Send an image message to the specified chat

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

- **Usage**:

```sh
x claw qywx send --image [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the image file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Qywx chatid |


### x claw qywx send --file

Send a file to the specified chat


- **Examples**:

Send a file to the specified chat

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **Usage**:

```sh
x claw qywx send --file [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Qywx chatid |


### x claw qywx update-offset

Update the read offset to the specified line number, marking messages up to that line as read


- **Examples**:

Scenario: Mark first 100 messages for chatid as read; start from 101 next time

```sh
x claw qywx update-offset mychatid 100
```

- **Usage**:

```sh
x claw qywx update-offset <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Qywx chatid |
| `#2` | The line number to update the offset to |
