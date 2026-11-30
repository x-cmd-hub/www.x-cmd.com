---
url: /ja/mod/lsio.md
---
# x lsio

LinuxServer.io は、高品質な Docker コンテナイメージの提供に注力するコミュニティプロジェクトです。提供するイメージは nginx、ffmpeg などのさまざまな一般的なサーバーアプリケーションやツールをカバーしています。

このモジュールは、LinuxServer.io が提供するイメージをより効果的に利用できるように設計されています。

## 使用例

linuxserver.io チームが提供するすべての Docker 镜像を一覧表示する。

```sh
x lsio ls
```

linuxserver/code-server イメージの README.md を取得する。

```sh
x lsio readme code-server
```

linuxserver/nginx イメージの設定用の compose テンプレートファイルを生成する。

```sh
x lsio init nginx
```

linuxserver/ffmpeg イメージの README.md ファイルの内容に基づいて AI チャットを有効にする。

```sh
x lsio chat ffmpeg
```

linuxserver.io のウェブサイトで指定内容を検索する

```sh
x lsio : ffmpeg
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x lsio ls](/ja/mod/lsio/ls.md) | linuxserver.io が提供するすべての Docker 镜像を一覧表示する |
| [x lsio readme](/ja/mod/lsio/readme.md) | 指定した linuxserver の Docker 镜像の README.md を取得する |
| [x lsio init](/ja/mod/lsio/init.md) | 設定用镜像を構築するための compose テンプレートファイルを生成する |
| [x lsio chat](/ja/mod/lsio/chat.md) | イメージの README.md ファイルの内容に基づいて AI チャットを開始する |
| [x lsio ddgo](/ja/mod/lsio/ddgo.md) | linuxserver.io のウェブサイトで指定内容を検索する |
