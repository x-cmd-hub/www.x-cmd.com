---
url: /mod/termux/sms.md
---
# x termux sms

Mobile SMS management.

## Examples

sending a text message

```sh
x termux sms send -n <telephone number> <content>
```

Read and list SMS content

```sh
x termux sms ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | sending a text message. |
| [x termux sms ls](#x-termux-sms-ls) | Read and list SMS content (using fzf for beautification by default). |


### x termux sms send

sending a text message.


- **Usage**:

```sh
x termux sms send <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | SMS content. |


### x termux sms ls

Read and list SMS content (using fzf for beautification by default).


- **Usage**:

```sh
x termux sms ls
```