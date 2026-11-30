---
url: /ja/mod/umami/site.md
---
# x umami site

ウェブサイトの管理とトラッキング

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | 追跡中のすべてのウェブサイトを一覧表示する |
| [x umami site create](#x-umami-site-create) | ウェブサイトを作成する |
| [x umami site active](#x-umami-site-active) | ウェブサイト上のアクティブユーザー数を取得する |
| [x umami site event](#x-umami-site-event) | 指定した時間範囲内のイベントを取得する |
| [x umami site pv](#x-umami-site-pv) | 指定した時間範囲内のページビュー数を取得する |
| [x umami site stats](#x-umami-site-stats) | ウェブサイトの集計統計を取得する |
| [x umami site metric](#x-umami-site-metric) | 指定した時間範囲内の指標を取得する |
| [x umami site reset](#x-umami-site-reset) | ウェブサイトに関連するすべてのデータを削除してリセットする |


### x umami site ls

追跡中のすべてのウェブサイトを一覧表示する


- **使用例**:

ウェブサイトを一覧表示（デフォルトは対話形式）

```sh
x umami site ls
```

CSV 形式で一覧表示

```sh
x umami site ls --csv
```

TSV 形式で一覧表示

```sh
x umami site ls --tsv
```

JSON 形式で一覧表示

```sh
x umami site ls --json
```

- **使用方法**:

```sh
x umami site ls
```

### x umami site create

ウェブサイトを作成する


- **使用例**:

ウェブサイトを作成する

```sh
x umami site create mysite example.com
```

チーム配下にウェブサイトを作成する

```sh
x umami site create mysite example.com --teamId <team-id>
```

共有 ID を指定してウェブサイトを作成する

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **使用方法**:

```sh
x umami site create <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Umami におけるウェブサイト名 |
| `#2` | 追跡対象ウェブサイトの完全ドメイン名 |


### x umami site active

ウェブサイト上のアクティブユーザー数を取得する


- **使用例**:

ウェブサイトのアクティブユーザーを取得（デフォルトは対話テーブル）

```sh
x umami site active x-cmd
```

アクティブユーザーを取得（生データ）

```sh
x umami site active x-cmd --raw
```

アクティブユーザーを JSON 形式で取得

```sh
x umami site active x-cmd --json
```

ウェブサイト ID でアクティブユーザーを取得

```sh
x umami site active .id=abc123
```

- **使用方法**:

```sh
x umami site active <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;websiteId&gt; |


### x umami site event

指定した時間範囲内のイベントを取得する


- **使用例**:

ウェブサイトのイベントを取得（デフォルトは対話テーブル）

```sh
x umami site event x-cmd
```

ウェブサイトのイベントを取得（生データ）

```sh
x umami site event x-cmd --raw
```

ウェブサイトのイベントを JSON 形式で取得

```sh
x umami site event x-cmd --json
```

日別のイベントを取得

```sh
x umami site event x-cmd --unit day
```

時間範囲内のイベントを取得

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

タイムゾーンを指定してイベントを取得

```sh
x umami site event x-cmd --timezone America/New_York
```

- **使用方法**:

```sh
x umami site event <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;websiteId&gt; |


### x umami site pv

指定した時間範囲内のページビュー数を取得する


- **使用例**:

ページビュー数を取得（デフォルトは対話テーブル）

```sh
x umami site pv x-cmd
```

ページビュー数を取得（生データ）

```sh
x umami site pv x-cmd --raw
```

ページビュー数を JSON 形式で取得

```sh
x umami site pv x-cmd --json
```

日別のページビュー数を取得

```sh
x umami site pv x-cmd --unit day
```

月別のページビュー数を取得

```sh
x umami site pv x-cmd --unit month
```

時間範囲内のページビュー数を取得

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

タイムゾーンを指定してページビュー数を取得

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **使用方法**:

```sh
x umami site pv <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;workflow_id&gt; |


### x umami site stats

ウェブサイトの集計統計を取得する


- **使用例**:

ウェブサイトの統計を取得（デフォルトは対話テーブル）

```sh
x umami site stat x-cmd
```

生形式の出力を取得

```sh
x umami site stat x-cmd --raw
```

統計を JSON 形式で取得

```sh
x umami site stat x-cmd --json
```

国別に統計を絞り込む

```sh
x umami site stat x-cmd --country CN
```

OS 別に統計を絞り込む

```sh
x umami site stat x-cmd --os linux
```

- **使用方法**:

```sh
x umami site stats <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;websiteId&gt; |


### x umami site metric

指定した時間範囲内の指標を取得する


- **使用例**:

URL の統計を取得（デフォルトは対話テーブル）

```sh
x umami site metric x-cmd --type url
```

URL の統計を取得（生データ）

```sh
x umami site metric x-cmd --type url --raw
```

国別の分布を取得

```sh
x umami site metric x-cmd --type country
```

ブラウザの統計を取得

```sh
x umami site metric x-cmd --type browser
```

OS の統計を取得

```sh
x umami site metric x-cmd --type os
```

デバイスの統計を取得

```sh
x umami site metric x-cmd --type device
```

リファラーの統計を取得

```sh
x umami site metric x-cmd --type referrer
```

イベントの統計を取得

```sh
x umami site metric x-cmd --type event
```

上位 10 件の URL を取得

```sh
x umami site metric x-cmd --type url --limit 10
```

時間範囲内の国別分布を取得

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **使用方法**:

```sh
x umami site metric <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;workflow_id&gt; |


### x umami site reset

ウェブサイトに関連するすべてのデータを削除してリセットする


- **使用例**:

ウェブサイトをリセット（すべてのデータを削除）

```sh
x umami site reset x-cmd
```

ID でウェブサイトをリセット

```sh
x umami site reset .id=abc123
```

- **使用方法**:

```sh
x umami site reset <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;workflow_id&gt; |
