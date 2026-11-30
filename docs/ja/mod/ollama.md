---
url: /ja/mod/ollama.md
---
# x ollama

Ollama のコマンドラインクライアントツール。ローカルで大規模言語モデルを実行するためのオープンソースフレームワークです。

## 使用例

リモートモデルの閲覧とダウンロードのための対話型 UI

```sh
x ollama la
```

ローカルにダウンロードしたモデルを表示する

```sh
x ollama ls
```

ファイルの内容を中国語に翻訳する（エイリアスを使用）

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

CentOS に関するウィキペディアの内容に基づいて対話する

```sh
x wkp extract CentOS | @o
```

ファイルの内容を中国語に翻訳する

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

ollama をインストールする

```sh
x ollama install
```

mistral モデルをダウンロードする

```sh
x ollama pull mistral
```
## はじめに



x ollama モジュールは、大規模言語モデルをローカルに展開するためのオープンソースフレームワーク Ollama のコマンドラインクライアントです。x-cmd が駆動し、主に Posix Shell、AWK、Curl を使って実装しています。

## 使用方法

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--help`, `-h` | ollama のヘルプ |
| `--version`, `-v` | バージョン情報を表示する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ollama init](/ja/mod/ollama/init.md) | 対話モードで設定を初期化する |
| [x ollama --cfg](/ja/mod/ollama/--cfg.md) | モデルの設定を管理する |
| [x ollama chat](/ja/mod/ollama/chat.md) | モデルと対話する |
| [x ollama install](/ja/mod/ollama/install.md) | ollama をインストールする |
| [x ollama uninstall](/ja/mod/ollama/uninstall.md) | ollama をアンインストールする |
| [x ollama serve](/ja/mod/ollama/serve.md) | ollama を起動する |
| [x ollama create](/ja/mod/ollama/create.md) | Modelfile からモデルを作成する |
| [x ollama la](/ja/mod/ollama/la.md) | リモートモデルの閲覧と管理のための対話型 UI |
| [x ollama show](/ja/mod/ollama/show.md) | モデルの情報を表示する |
| [x ollama run](/ja/mod/ollama/run.md) | モデルを実行する |
| [x ollama pull](/ja/mod/ollama/pull.md) | レジストリからモデルを取得する |
| [x ollama push](/ja/mod/ollama/push.md) | モデルをレジストリにプッシュする |
| [x ollama help](/ja/mod/ollama/help.md) | 任意的命令のヘルプ |
| [x ollama ls](/ja/mod/ollama/ls.md) | ローカルにダウンロードしたモデルを表示する |
| [x ollama cp](/ja/mod/ollama/cp.md) | モデルをコピーする |
| [x ollama rm](/ja/mod/ollama/rm.md) | モデルを削除する |
