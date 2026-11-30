---
url: /mod/feishu/--cfg.md
---
# x feishu --cfg

manage configuration for Feishu


::: info
Instructions for get the webhook url for Feishu group bot: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Examples

Setup webhook url for default initialization

```sh
x feishu --cfg webhook=<webhook_url>
```

## Usage

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | `webhook=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Setting Feishu config |
| [x feishu --cfg get](#x-feishu-cfg-get) | Output Feishu config |


### x feishu --cfg set

Setting Feishu config


- **Usage**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `webhook=` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | webhook url |


### x feishu --cfg set webhook=

webhook url


- **Usage**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Output Feishu config


- **Usage**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | configure key. empty output all<br>`webhook` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
