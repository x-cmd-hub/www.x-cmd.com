---
url: /mod/weixin/--cfg.md
---
# x weixin --cfg

WeChat configuration management


::: info
WeChat iLink bot configuration. You need bot_token, bot_id, and user_id after QR login.
:::


## Examples

Set bot configuration

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## Usage

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | Set WeChat config |
| [x weixin --cfg get](#x-weixin-cfg-get) | Output WeChat config |


### x weixin --cfg set

Set WeChat config


- **Usage**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | Bot token (from QR login) |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | Bot ID (from QR login) |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | User ID (from QR login) |


### x weixin --cfg set bot_token=

Bot token (from QR login)


- **Usage**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

Bot ID (from QR login)


- **Usage**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

User ID (from QR login)


- **Usage**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

Output WeChat config


- **Usage**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | configure key. empty output all<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
