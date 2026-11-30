---
url: /ja/mod/umami/session.md
---
# x umami session

セッション関連の操作

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | ウェブサイトのセッション統計を取得 |


### x umami session stat

ウェブサイトのセッション統計を取得


- **使用例**:

セッション統計を取得（デフォルトは対話テーブル）

```sh
x umami session stat x-cmd
```

セッション統計を JSON 形式で取得

```sh
x umami session stat x-cmd --json
```

時間範囲内のセッション統計を取得

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

国別にセッション統計を絞り込む

```sh
x umami session stat x-cmd --country CN
```

OS 別にセッション統計を絞り込む

```sh
x umami session stat x-cmd --os linux
```

ブラウザ別にセッション統計を絞り込む

```sh
x umami session stat x-cmd --browser chrome
```

デバイス別にセッション統計を絞り込む

```sh
x umami session stat x-cmd --device mobile
```

URL 別にセッション統計を絞り込む

```sh
x umami session stat x-cmd --url /page
```

リファラー別にセッション統計を絞り込む

```sh
x umami session stat x-cmd --referrer google.com
```

- **使用方法**:

```sh
x umami session stat <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト &lt;name&gt; または .id=&lt;websiteId&gt; |
