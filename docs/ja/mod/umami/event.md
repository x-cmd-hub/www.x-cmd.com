---
url: /ja/mod/umami/event.md
---
# x umami event

イベントデータを取得

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | 指定した時間範囲内のウェブサイトイベントおよびフィールドキーのレコード数を取得する |
| [x umami event field](#x-umami-event-field) | 指定した時間範囲内のウェブサイトフィールドキーと値のレコード数を取得する |
| [x umami event stat](#x-umami-event-stat) | 指定した時間範囲内のウェブサイトイベント、フィールド、レコードのサマリーを取得する |


### x umami event ls

指定した時間範囲内のウェブサイトイベントおよびフィールドキーのレコード数を取得する


- **使用例**:

イベント一覧を取得（デフォルトは対話テーブル）

```sh
x umami event ls x-cmd
```

イベントを CSV 形式で取得

```sh
x umami event ls x-cmd --csv
```

イベントを JSON 形式で取得

```sh
x umami event ls x-cmd --raw
```

時間範囲内のイベントを取得

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

イベント名で絞り込む

```sh
x umami event ls x-cmd --event pageview
```

- **使用方法**:

```sh
x umami event ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;workflow_id&gt; |


### x umami event field

指定した時間範囲内のウェブサイトフィールドキーと値のレコード数を取得する


- **使用例**:

イベントフィールド統計を取得（デフォルトは対話テーブル）

```sh
x umami event field x-cmd
```

フィールド統計を CSV 形式で取得

```sh
x umami event field x-cmd --csv
```

フィールド統計を JSON 形式で取得

```sh
x umami event field x-cmd --raw
```

時間範囲内のフィールド統計を取得

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **使用方法**:

```sh
x umami event field <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;workflow_id&gt; |


### x umami event stat

指定した時間範囲内のウェブサイトイベント、フィールド、レコードのサマリーを取得する


- **使用例**:

イベント統計のサマリーを取得

```sh
x umami event stat x-cmd
```

統計を JSON 形式で取得

```sh
x umami event stat x-cmd --json
```

時間範囲内の統計を取得

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **使用方法**:

```sh
x umami event stat <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;workflow_id&gt; |
