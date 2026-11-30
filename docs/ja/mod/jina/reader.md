---
url: /ja/mod/jina/reader.md
---
# x jina reader

ウェブサイトのデータを取得する

## 使用例

x-cmd ウェブサイトの内容を取得し、Markdown 形式で返す

```sh
x jina reader https://x-cmd.com
```

x-cmd ウェブサイトの内容を取得し、HTML 形式で返す

```sh
x jina reader --html https://x-cmd.com
```

ローカルやサーバーのキャッシュを使わずに x-cmd ウェブサイトの内容を取得する

```sh
x jina reader --nocache https://x-cmd.com
```

## 使用方法

```sh
x jina reader|r [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ウェブサイト URL |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--html` | 結果を html 形式で出力する |
| `--txt` | 結果を txt 形式で出力する |
| `--md` | 結果を markdown 形式で出力する |
| `--nocache` | ローカルやサーバーのキャッシュを使用しない |
| `--screenshot` | スクリーンショットを出力する |
| `--imagecaption` | ウェブサイト上の画像の内容を説明する |
