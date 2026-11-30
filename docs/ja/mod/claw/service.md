---
url: /ja/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

x claw のバックグラウンドサービスを管理する


::: tip サービス操作は x claw start/stop/restart/status/log で直接呼び出すこともできます。
install/uninstall は自動起動のサービス項目を登録または削除するために使用します。
:::


## 使用例

例: claw バックグラウンドサービスを開始する

```sh
x claw service start
```

例: claw を起動時サービスとして登録する

```sh
x claw service install
```

例: 起動時サービスから claw を削除する

```sh
x claw service uninstall
```

例: claw サービスの状態を確認する

```sh
x claw service status
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | x claw のバックグラウンドサービスを開始する |
| [x claw service stop](#x-claw-service-stop) | x claw のバックグラウンドサービスを停止する |
| [x claw service restart](#x-claw-service-restart) | x claw のバックグラウンドサービスを再起動する |
| [x claw service status](#x-claw-service-status) | x claw サービスの状態を表示する |
| [x claw service log](#x-claw-service-log) | x claw サービスのログを表示する |
| [x claw service install](#x-claw-service-install) | x claw を起動時サービスとして登録する |
| [x claw service uninstall](#x-claw-service-uninstall) | 起動時サービスから x claw を削除する |


### x claw service start

x claw のバックグラウンドサービスを開始する



::: tip x-claw-service デーモンのみを開始し、IM プラットフォームは自動的に接続されません。
起動後、`x claw connect <im>` で好きなプラットフォームに接続できます。例:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    有効な IM チャットがある場合、サービスハートビートが接続を維持します。



    ない場合は、推奨される準備できたプラットフォームがログに出力されます。
:::


- **使用例**:

シナリオ: claw のバックグラウンドサービスを開始する

```sh
x claw start
```

シナリオ: サービス開始後に WeChat を手動で接続する

```sh
x claw connect weixin
```

シナリオ: サービス開始後にすべての Feishu グループを手動で接続する

```sh
x claw connect feishu:groups
```

- **使用方法**:

```sh
x claw service start
```

### x claw service stop

x claw のバックグラウンドサービスを停止する



::: tip
X-Claw のバックグラウンドサービスとハートビートワーカーを停止します。IM プラットフォームから切断するには `x claw disconnect` を使用してください。
:::


- **使用例**:

シナリオ: claw のバックグラウンドサービスとハートビートワーカーを完全に停止する

```sh
x claw stop
```

- **使用方法**:

```sh
x claw service stop
```

### x claw service restart

x claw のバックグラウンドサービスを再起動する



::: tip x-claw-service デーモンを再起動し、すべてのアクティブな IM 接続を復元します。
アクティブな IM チャットがない場合、自动で接続されるプラットフォームはありません。

接続の管理には `x claw connect <im>` / `x claw disconnect <im>` を使用してください。
:::


- **使用例**:

シナリオ: サービスを再起動してアクティブな IM 接続を復元する

```sh
x claw restart
```

シナリオ: 設定変更後にゲートウェイを再起動する

```sh
x claw restart
```

- **使用方法**:

```sh
x claw service restart
```

### x claw service status

x claw サービスの状態を表示する



::: tip デフォルトでは Overview / Heartbeat / IM Connections / Cron Jobs を含む人間向けのブロック形式で出力します。
機械可読な出力が必要な場合は `x claw status --yaml` を使ってください。
:::


- **使用例**:

シナリオ: ゲートウェイが稼働中かをすばやく確認し、IM 接続とエージェントの状態を調べます

```sh
x claw status
```

シナリオ: スクリプトで解析できるよう YAML を出力する

```sh
x claw status --yaml
```

- **使用方法**:

```sh
x claw service status [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yaml` | 機械可読な YAML を出力する（従来版の x claw status と同じ動作） |


### x claw service log

x claw サービスのログを表示する



::: tip ログには、すべての IM プラットフォームのメッセージ処理とハートビート記録が含まれます。
デフォルトでは最新 50 件のログを表示し、続いてリアルタイムの出力を追尾します。

複数行のエントリ（例: Agent の出力）にも対応しています。

`D|claw:` のデバッグログはデフォルトで非表示です。表示するには --debug を使用してください。

ハートビートログには識別しやすいように [HB] プレフィックスが付きます。
:::


- **使用例**:

シナリオ: 最新 50 件のログエントリをリアルタイムで確認し、最近のメッセージ処理やハートビートの問題を調査する

```sh
x claw log
```

シナリオ: 直近 30 分間のログを確認する

```sh
x claw log --since 30m
```

シナリオ: 最新 100 件のログエントリを確認する

```sh
x claw log --last 100
```

シナリオ: 完全な履歴ログを確認する

```sh
x claw log --all
```

シナリオ: claw のデバッグ情報を含む完全なログを確認する

```sh
x claw log --debug
```

- **使用方法**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--since` |  | 指定した時刻以降のログを表示する |
| `--last` |  | トップレベルのログエントリ末尾 N 件のみ表示する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--all` | 完全な履歴を出力する（デフォルトでは最新 50 件を表示） |
| `--debug` | claw モジュールのデバッグログを表示する（デフォルトでは非表示） |


### x claw service install

x claw を起動時サービスとして登録する



::: tip サービスが実行されていない場合、登録前に開始されます。
登録後は、システムのブート時に claw が自動的に起動します。
:::


- **使用例**:

例: claw を起動時サービスとして登録する

```sh
x claw service install
```

例: デプロイ後に自動起動を有効にする

```sh
x claw service install
```

- **使用方法**:

```sh
x claw service install
```

### x claw service uninstall

起動時サービスから x claw を削除する



::: tip
サービスはブート時に自動起動しなくなりますが、実行中のサービスは停止されません。
:::


- **使用例**:

例: 起動時サービスから claw を削除する

```sh
x claw service uninstall
```

例: アンインストール前に起動時のエントリを整理する

```sh
x claw service uninstall
```

- **使用方法**:

```sh
x claw service uninstall
```