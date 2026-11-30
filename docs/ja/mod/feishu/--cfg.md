---
url: /ja/mod/feishu/--cfg.md
---
# x feishu --cfg

Feishu の設定を管理する


::: info
Feishu グループボットの Webhook URL の取得手順: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## 使用例

デフォルト初期化用の Webhook URL を設定する

```sh
x feishu --cfg webhook=<webhook_url>
```

## 使用方法

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | `webhook=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Feishu の設定を行う |
| [x feishu --cfg get](#x-feishu-cfg-get) | Feishu の設定を出力する |


### x feishu --cfg set

Feishu の設定を行う


- **使用方法**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `webhook=` |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | WebhookのURL |


### x feishu --cfg set webhook=

WebhookのURL


- **使用方法**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Feishu の設定を出力する


- **使用方法**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 設定キー。空の場合はすべて表示<br>`webhook` |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
