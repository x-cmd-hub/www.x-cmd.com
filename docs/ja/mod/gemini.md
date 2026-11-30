---
url: /ja/mod/gemini.md
---
# x gemini

Gemini AI モデルを使う


::: tip
- Gemini API キーの取得: https://aistudio.google.com/app/api-keys
- 対話式環境では `x gemini init` で設定を初期化します。設定情報はローカルに保存されます
- コマンド `x gemini --cfg apikey=<apikey>` を実行してアクセスキーを追加できます
- @gemini コマンドからすぐに利用できます
- 注意: x-cmd の gemini モジュール（@gemini を含む）は Gemini API に基づいており、Google 公式の gemini-cli ではありません。公式 CLI を使用するには `x env use gemini-cli` を実行し、その後 `gemini` コマンドを使用してください
:::


## 使用例

Git コミットメッセージを生成する

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

ファイルの内容を中国語に翻訳する（エイリアスを使用）

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

画像を AI にアップロードしてコンテンツを生成する（エイリアスを使用）

```sh
@gemini --file pic.jpg  what is it
```

ファイルの内容を中国語に翻訳する

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

消費したトークン数を計算する

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

すべてのモデルを一覧表示する

```sh
x gemini model ls
```

CentOS のウィキペディア内容に基づいてチャットする

```sh
x wkp extract CentOS | @gemini
```
## はじめに



Gemini モジュールは、Google の大規模モデル Gemini のコマンドラインツールで、x-cmd が駆動し、主に posix shell、awk、curl を使って実装しています。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gemini init](/ja/mod/gemini/init.md) | 対話モードで設定を初期化する |
| [x gemini --cfg](/ja/mod/gemini/--cfg.md) | apikey などの設定項目を管理 |
| [x gemini --cur](/ja/mod/gemini/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x gemini model](/ja/mod/gemini/model.md) | モデル情報を取得する |
| [x gemini chat](/ja/mod/gemini/chat.md) | gemini とチャットする |
| [x gemini gg](/ja/mod/gemini/gg.md) | Gemini AI の Google Search ツールを呼び出す。既定では検索結果の出典 URL を出力しない |
| [x gemini cli](/ja/mod/gemini/cli.md) | Google が公式リリースした Gemini CLI の利用 |
