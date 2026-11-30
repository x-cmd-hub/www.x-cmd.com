---
url: /ja/mod/tailer/test.md
---
# x tailer test

tailer のスループットとレイテンシ performancesをテストする

## 使用例

例: デフォルトで10000メッセージのテスト

```sh
x tailer test
```

例: 50000 メッセージをテストする

```sh
x tailer test --count 50000
```

例: GC しきい値を 20000 メッセージに設定する

```sh
x tailer test --gc 20000
```

例: 500 メッセージでバッチ書き込みサイズを設定する

```sh
x tailer test --batch-size 500
```

例: テストディレクトリに /tmp/tailer_test を使用します

```sh
x tailer test --dir /tmp/tailer_test
```

例: Docker コンテナ内で送信を実行する

```sh
x tailer test --docker
```

例: bash:3 イメージでテストする

```sh
x tailer test --docker --docker-image bash:3
```

例: bash:3 イメージと bash shell でテストする

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## 使用方法

```sh
x tailer test [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--count` |  | 送信するメッセージ数、デフォルト 10000 |
| `--dir` |  | テストディレクトリのパス、デフォルト ./.tmp |
| `--batch-size` |  | レイテンシーファイル書き込みのバッチサイズ、デフォルト 1000 |
| `--gc` |  | キューの GC しきい値。この数のメッセージを処理したあとキューファイルをローテートする。デフォルト 10000 |
| `--docker-image` |  | Docker イメージ名、デフォルト ubuntu |
| `--docker-shell` |  | Docker コンテナ内で使用する shell、デフォルト bash |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--docker` | Docker コンテナ内で送信を実行する |
