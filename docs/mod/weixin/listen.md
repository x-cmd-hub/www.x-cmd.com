---
url: /mod/weixin/listen.md
---
# x weixin listen

Long-poll for WeChat messages

## Examples

Start listening for messages

```sh
x weixin listen poll
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | Long-poll for new messages |


### x weixin listen poll

Long-poll for new messages


- **Usage**:

```sh
x weixin listen poll [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Poll timeout in milliseconds |
