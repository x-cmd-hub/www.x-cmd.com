---
url: /ja/mod/feishu/abot.md
---
# x feishu abot

Feishu インテリジェントボットを使用してメッセージを送信し、リスナーサービスを管理する

## 使用例

インテリジェントボットを使用してテキストメッセージを送信する

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

インテリジェントボットを使用して指定のメッセージに返信する

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

指定したメッセージに絵文字リアクションを追加する

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

指定したメッセージから絵文字リアクションを削除する

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

インテリジェントボットのリスナーサービスを開始する

```sh
x feishu abot service start
```

指定したチャットのデータファイルのパスを表示する

```sh
x feishu abot data which <chat_id>
```

現在のアプリの基本情報を取得する

```sh
x feishu abot info
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Feishu アプリの基本情報を取得する |
| [x feishu abot send](#x-feishu-abot-send) | Feishu インテリジェントボットを使用してメッセージを送信する |
| [x feishu abot reply](#x-feishu-abot-reply) | Feishu インテリジェントボットを使用して指定のメッセージに返信する |
| [x feishu abot reaction](#x-feishu-abot-reaction) | メッセージの絵文字リアクションを管理する |
| [x feishu abot service](#x-feishu-abot-service) | スマートボットのリスナーサービスを管理する |
| [x feishu abot data](#x-feishu-abot-data) | スマートボットのデータファイルを管理する |


### x feishu abot info

Feishu アプリの基本情報を取得する



::: tip app_id は Feishu アプリの一意な識別子です (形式: cli_xxxxx)。Feishu オープンプラットフォームでアプリを作成するときに取得します
--appid を省略すると me が使われ、現在設定されているアプリの問い合わせと同等になります

他のアプリの情報を取得するには「Get app info」スコープ (admin:app.info:readonly) が必要です
:::

::: tip open_id（デフォルト）— 現在のアプリ内のユーザーを識別します。同じユーザーでもアプリごとに open_id は異なります
--id_type は応答内のユーザーフィールド（例: creator_id、owner_id）の ID 種別を指定します


union_id — 同一開発者のアプリ群内でユーザーを識別します。同一開発者の複数アプリ間で同じユーザーを紐付けるのに便利です

user_id — テナント内のユーザーを識別します。テナント内の全アプリで共通です（contact:user.employee_id:readonly のスコープが必要）

ほとんどの場合はデフォルトの open_id のままでよく、アプリ間やテナント間でユーザーを紐付ける必要がある場合のみ切り替えてください
:::


- **使用例**:

現在のアプリの情報を取得する（--appid me と同じ）

```sh
x feishu abot info
```

特定のアプリの情報を取得する

```sh
x feishu abot info --appid <app_id>
```

- **使用方法**:

```sh
x feishu abot info [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | App ID (デフォルトは me、現在のアプリ) |
| `--lang` &lt;lang&gt; |  | 言語（zh_cn / en_us / ja_jp、デフォルトは zh_cn） |
| `--id_type` &lt;id_type&gt; |  | ユーザーIDの種別（open_id / union_id / user_id、デフォルトは open_id） |


### x feishu abot send

Feishu インテリジェントボットを使用してメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

指定したチャットに画像メッセージを送信する

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

指定したチャットにファイルを送信する

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

ファイルから Markdown カードを送信する（コードブロックやテーブルを含む完全な Markdown）

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | 指定したチャットにテキストメッセージを送信する |
| [x feishu abot send --image](#x-feishu-abot-send-image) | 指定したチャットに画像メッセージを送信する |
| [x feishu abot send --file](#x-feishu-abot-send-file) | 指定したチャットにファイルを送信する |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Markdown カードメッセージを送信する（Feishu Schema 2.0 インタラクティブカード、コードブロックやテーブルを含む完全な Markdown に対応） |


### x feishu abot send --text

指定したチャットにテキストメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

--messageid を指定すると、送信ではなくそのメッセージへの返信になる

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

テキストメッセージを送信してデータファイルに保存する

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **使用方法**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 対象メッセージのID。設定するとそのメッセージへの返信として送信する（reply API を使用するため --chatid は省略可） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--fp` | 送信したメッセージの内容をデータファイルに記録する |


### x feishu abot send --image

指定したチャットに画像メッセージを送信する


- **使用例**:

指定したチャットに画像メッセージを送信する

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

画像を送信してデータファイルに保存する

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **使用方法**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 対象メッセージのID。設定するとそのメッセージへの返信として送信する（reply API を使用するため --chatid は省略可） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--fp` | 画像のローカルコピーを保存し、そのパスをデータファイルに記録する |


### x feishu abot send --file

指定したチャットにファイルを送信する


- **使用例**:

指定したチャットにファイルを送信する

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

ファイルを送信してデータファイルに保存する

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **使用方法**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 対象メッセージのID。設定するとそのメッセージへの返信として送信する（reply API を使用するため --chatid は省略可） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x feishu abot send --card

Markdown カードメッセージを送信する（Feishu Schema 2.0 インタラクティブカード、コードブロックやテーブルを含む完全な Markdown に対応）


- **使用例**:

Markdown ファイルをカードとして送信する（最も一般的な使い方）

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

1行の Markdown 文字列を送信する（太字、リンク絵文字に対応）

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

stdin からのコマンド出力をカードの本文としてパイプする

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **使用方法**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 対象メッセージのID。設定するとそのメッセージへの返信として送信する（reply API を使用するため --chatid は省略可） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | ファイルから Markdown コンテンツを読み込む |
| `--fp` | 送信したカードの内容をデータファイルに記録する |
| `-j`, `--json` | Feishu API からの生の JSON レスポンスを出力する |


### x feishu abot reply

Feishu インテリジェントボットを使用して指定のメッセージに返信する


- **使用例**:

指定のメッセージに返信する

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

指定のメッセージにスレッド形式で返信する

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **使用方法**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | テキスト内容を返信する (Markdown 対応) |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 返信対象のメッセージ ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--thread` | スレッド形式で返信する |
| `-j`, `--json` | Feishu API からの生の JSON レスポンスを出力する |


### x feishu abot reaction

メッセージの絵文字リアクションを管理する



::: tip emoji_type で使用できる値は、Feishu の絵文字リファレンスを参照してください:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

よく使う値: SMILE、THUMBSUP、DONE、OK、HEART など

add は rm に必要な reaction_id を返します。削除できるのは自分が追加したリアクションのみです
:::


- **使用例**:

指定したメッセージに THUMBSUP リアクションを追加する

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

メッセージから指定された絵文字リアクションを削除する

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | 指定したメッセージに絵文字リアクションを追加する |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | 指定したメッセージから絵文字リアクションを削除する |


### x feishu abot reaction add

指定したメッセージに絵文字リアクションを追加する


- **使用例**:

指定したメッセージに THUMBSUP リアクションを追加する

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

指定したメッセージに SMILE リアクションを追加する

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **使用方法**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 絵文字の種類（例: SMILE、THUMBSUP、DONE） |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 対象メッセージのID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-j`, `--json` | Feishu API からの生の JSON レスポンスを出力する |


### x feishu abot reaction rm

指定したメッセージから絵文字リアクションを削除する


- **使用例**:

メッセージから指定された絵文字リアクションを削除する

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **使用方法**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 削除するリアクションの ID (reaction add が返します) |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 対象メッセージのID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-j`, `--json` | Feishu API からの生の JSON レスポンスを出力する |


### x feishu abot service

スマートボットのリスナーサービスを管理する



::: tip リスニングモードは2種類あります:
1. --admin — プライベートチャットモード（デフォルト）。ボット作成者とボットとのプライベートチャットをリスニングします

   初回起動時は owner chat_id の設定が必要です。サービス名: x-feishu-admin-listener

   設定コマンド: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — グループチャットモード

   chat_id なし: 全グループ一覧を自動取得し、各グループをリスニングします。サービス名: x-feishu-group-listener

   chat_id あり: 指定したグループをリスニングします。サービス名: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
chat_id の取得方法: ページ -&gt; 右上の設定 -&gt; 下の方にあります
:::


- **使用例**:

リスナーサービスを開始する（プライベートチャットモード）

```sh
x feishu abot service start
```

プライベートチャットモードで開始する

```sh
x feishu abot service start --admin
```

グループチャットモードで開始し、すべてのグループを監視する

```sh
x feishu abot service start --group
```

グループチャットモードで開始し、指定したグループのメッセージを監視する

```sh
x feishu abot service start --group <chat_id>
```

リスナーサービスを停止する（プライベートチャットモード）

```sh
x feishu abot service stop
```

グループチャットモードのリスナーサービスを停止する

```sh
x feishu abot service stop --group
```

リスナーサービスの状態を確認する（プライベートチャットモード）

```sh
x feishu abot service status
```

グループチャットモードのサービス状態を確認する

```sh
x feishu abot service status --group
```

リスナーサービスを再起動する（プライベートチャットモード）

```sh
x feishu abot service restart
```

指定したチャットのサービスログを表示する

```sh
x feishu abot service log <chat_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | インテリジェントボットのリスナーサービスを開始する |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | インテリジェントボットのリスナーサービスを停止する |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | インテリジェントボットのリスナーサービスを再起動する |
| [x feishu abot service status](#x-feishu-abot-service-status) | インテリジェントボットのリスナーサービスの状態を表示する |
| [x feishu abot service log](#x-feishu-abot-service-log) | インテリジェントボットのリスナーサービスのログを表示する |


### x feishu abot service start

インテリジェントボットのリスナーサービスを開始する


- **使用例**:

インテリジェントボットのリスナーサービスを開始する（プライベートチャットモード）

```sh
x feishu abot service start
```

プライベートチャットモードで開始する

```sh
x feishu abot service start --admin
```

グループチャットモードで開始し、すべてのグループを監視する

```sh
x feishu abot service start --group
```

グループチャットモードで開始し、指定したグループのメッセージを監視する

```sh
x feishu abot service start --group <chat_id>
```

- **使用方法**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--group` |  | グループチャットモードで開始する。chat_id を指定しない場合はすべてのグループを監視する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--admin` | プライベートチャットモードで開始する |


### x feishu abot service stop

インテリジェントボットのリスナーサービスを停止する


- **使用例**:

リスナーサービスを停止する（プライベートチャットモード）

```sh
x feishu abot service stop
```

プライベートチャットモードのリスナーサービスを停止する

```sh
x feishu abot service stop --admin
```

グループチャットモードのリスナーサービスを停止する

```sh
x feishu abot service stop --group
```

指定したグループのリスナーサービスを停止する

```sh
x feishu abot service stop --group <chat_id>
```

- **使用方法**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--group` |  | グループチャットモードのリスナーサービスを停止する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--admin` | プライベートチャットモードのリスナーサービスを停止する |


### x feishu abot service restart

インテリジェントボットのリスナーサービスを再起動する


- **使用例**:

リスナーサービスを再起動する（プライベートチャットモード）

```sh
x feishu abot service restart
```

プライベートチャットモードで再起動する

```sh
x feishu abot service restart --admin
```

グループチャットモードで再起動する

```sh
x feishu abot service restart --group
```

指定したグループのグループチャットモードで再起動する

```sh
x feishu abot service restart --group <chat_id>
```

- **使用方法**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--group` |  | グループチャットモードで再起動する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--admin` | プライベートチャットモードで再起動する |


### x feishu abot service status

インテリジェントボットのリスナーサービスの状態を表示する


- **使用例**:

リスナーサービスの状態を確認する（プライベートチャットモード）

```sh
x feishu abot service status
```

プライベートチャットモードのサービス状態を確認する

```sh
x feishu abot service status --admin
```

グループチャットモードのサービス状態を確認する

```sh
x feishu abot service status --group
```

指定したグループのリスナーサービスの状態を確認する

```sh
x feishu abot service status --group <chat_id>
```

- **使用方法**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--group` |  | グループチャットモードのサービス状態を確認する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--admin` | プライベートチャットモードのサービス状態を確認する |


### x feishu abot service log

インテリジェントボットのリスナーサービスのログを表示する


- **使用方法**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Chat ID（`x feishu group ls` で取得） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-n` | 末尾 n 行を表示する |
| `-f` | ログ出力を追従する |


### x feishu abot data

スマートボットのデータファイルを管理する


- **使用例**:

指定したチャットのデータファイルのパスを表示する

```sh
x feishu abot data which <chat_id>
```

送信済みメッセージの記録を出力する

```sh
x feishu abot data get <chat_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | 送信済みメッセージの記録を出力する |


### x feishu abot data get

送信済みメッセージの記録を出力する


- **使用例**:

指定したチャットの送信済みメッセージの記録を出力する

```sh
x feishu abot data get <chat_id>
```

- **使用方法**:

```sh
x feishu abot data get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Chat ID |
