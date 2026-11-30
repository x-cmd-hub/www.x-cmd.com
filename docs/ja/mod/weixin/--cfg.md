---
url: /ja/mod/weixin/--cfg.md
---
# x weixin --cfg

WeChat の設定管理


::: info
WeChat iLink ボットの設定。QR コードでログインした後に bot_token、bot_id、user_id が必要です。
:::


## 使用例

ボットの設定を指定

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## 使用方法

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | WeChat の設定を指定 |
| [x weixin --cfg get](#x-weixin-cfg-get) | WeChat の設定を出力 |


### x weixin --cfg set

WeChat の設定を指定


- **使用方法**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | ボットトークン（QR ログインで取得） |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | ボット ID（QR ログインで取得） |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | ユーザー ID（QR ログインで取得） |


### x weixin --cfg set bot_token=

ボットトークン（QR ログインで取得）


- **使用方法**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

ボット ID（QR ログインで取得）


- **使用方法**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

ユーザー ID（QR ログインで取得）


- **使用方法**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

WeChat の設定を出力


- **使用方法**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 設定名。空の場合はすべて出力<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
