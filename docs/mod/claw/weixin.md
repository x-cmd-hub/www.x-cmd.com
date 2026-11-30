---
url: /mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

WeChat message query tools

## Examples

Scenario: Send a text message to the weixin chat with chatid mychatid

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

Scenario: Batch review messages line 100-200 for chatid mychatid

```sh
x claw weixin get-msg mychatid 100:200
```

Scenario: After processing 100 messages, update read offset for this chatid

```sh
x claw weixin update-offset mychatid 100
```

Scenario: Get unread count for chatid to decide whether to spawn an Agent

```sh
x claw weixin unread-count mychatid
```

Scenario: Conditional read — fetch messages only when unread detected (has-unread uses exit code 0/1)

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | Send text/image/file/video messages. Note: the underlying `x weixin bot send` does not yet support `--chatid`, so all messages are still sent by a single WeChat account; `--chatid` is only used by claw to isolate sent records per chat. |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | Get sent message history for the specified chatid |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | Get messages by line range |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | Show unread message count (outputs number to stdout) |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | Show all recent unread messages |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts. |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | Update the read offset to the specified line number, marking messages up to that line as read |


### x claw weixin send

Send text/image/file/video messages. Note: the underlying `x weixin bot send` does not yet support `--chatid`, so all messages are still sent by a single WeChat account; `--chatid` is only used by claw to isolate sent records per chat.


- **Examples**:

Send a text message (--chatid is only used by claw for internal record isolation)

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

Send an image message (--chatid is only used by claw for internal record isolation)

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

Send a file message (--chatid is only used by claw for internal record isolation)

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

Send a video message (--chatid is only used by claw for internal record isolation)

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | Send a text message to the specified chat |
| [x claw weixin send --image](#x-claw-weixin-send-image) | Send an image message to the specified chat |
| [x claw weixin send --file](#x-claw-weixin-send-file) | Send a file to the specified chat |
| [x claw weixin send --video](#x-claw-weixin-send-video) | Send a video message to the specified chat |


### x claw weixin send --text

Send a text message to the specified chat


- **Examples**:

Send a text message to the specified chat

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Usage**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Text message content |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin chatid |


### x claw weixin send --image

Send an image message to the specified chat


- **Examples**:

Send an image message to the specified chat

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Usage**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the image file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin chatid |


### x claw weixin send --file

Send a file to the specified chat


- **Examples**:

Send a file to the specified chat

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Usage**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin chatid |


### x claw weixin send --video

Send a video message to the specified chat


- **Examples**:

Send a video message to the specified chat

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Usage**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the video file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin chatid |


### x claw weixin get-sent

Get sent message history for the specified chatid


- **Usage**:

```sh
x claw weixin get-sent <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Weixin chatid |


### x claw weixin get-msg

Get messages by line range


- **Usage**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Weixin chatid |
| `#2` | Line range (e.g. 100:200) or start line |
| `#3` | End line number (optional, used with start line) |


### x claw weixin unread-count

Show unread message count (outputs number to stdout)


- **Usage**:

```sh
x claw weixin unread-count <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Weixin chatid |


### x claw weixin recent-msg

Show all recent unread messages


- **Usage**:

```sh
x claw weixin recent-msg <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Weixin chatid |


### x claw weixin has-unread

Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts.


- **Examples**:

Scenario: Poll and read only when unread exists, avoiding empty runs

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Usage**:

```sh
x claw weixin has-unread <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Weixin chatid |


### x claw weixin update-offset

Update the read offset to the specified line number, marking messages up to that line as read


- **Examples**:

Scenario: Mark first 100 messages for chatid as read; start from 101 next time

```sh
x claw weixin update-offset mychatid 100
```

- **Usage**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Weixin chatid |
| `#2` | The line number to update the offset to |
