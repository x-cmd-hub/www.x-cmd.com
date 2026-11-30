---
url: /ja/mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

指定した IM プラットフォームに接続し、メッセージ監視チャネルを有効にします。複数のプラットフォームを同時に接続できます。


::: tip
接続前に、対応する IM のバックグラウンドサービスが起動していることを確認します。バックグラウンドサービスは接続時に自動的に起動し、切断時に自動的に停止します。
:::

::: tip
Feishu グループに接続する場合、chatid は oc_ で始まるグループ ID です。`x feishu group ls` で利用可能なグループとその ID を一覧できます。先に Feishu アプリを設定しておく必要があります (x feishu init)。
:::

::: tip
`x claw connect --ls` で有効な接続を確認する
:::


## 使用例

シナリオ: サービス起動後、WeChat・Telegram・すべての Feishu グループをまとめて接続する

```sh
x claw connect weixin telegram feishu:groups
```

シナリオ: 必要に応じて特定の Feishu グループに接続する (例: 特定のグループでの議論のため)

```sh
x claw connect feishu:oc_xxx
```

シナリオ: WeChat のみを接続する。単一プラットフォームのみで使う場合に適している

```sh
x claw connect weixin
```

シナリオ: 現在有効な IM 接続がどれか確認する

```sh
x claw connect --ls
```

## 使用方法

```sh
x claw connect [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | IM プラットフォーム識別子。複数指定可能。形式は `im` または `im:chatid` です。
weixin、telegram、qywx はそのまま名前を書けます。feishu は chatid が必要で、例えば `feishu:groups` や `feishu:oc_xxx` と指定します。
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ls` | 現在有効な接続を一覧表示する |
