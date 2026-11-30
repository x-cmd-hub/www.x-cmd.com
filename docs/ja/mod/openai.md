---
url: /ja/mod/openai.md
---
# x openai

OpenAI API を統合し、ChatGPT との会話、テキスト生成、画像生成、音声変換など powerful な AI 機能を提供します


::: tip
- OpenAI の API キーを取得: https://platform.openai.com/api-keys
- 設定を素早く初期化: 対話モードで `x openai init` を実行すると、設定がローカルに保存されます
- API キーを直接追加: `x openai --cfg apikey=<apikey>` を実行
:::


## 使用例

OpenAI を使って Git のコミットメッセージを生成する

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

OpenAI を使ってファイルの内容を中国語に翻訳する

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

ファイルの内容を中国語に翻訳する

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

犬の画像を生成する

```sh
x openai image create --prompt "a dog"
```

テキストを音声に変換

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## はじめに



openai モジュールは、OpenAI のモデルと対話するために x-cmd が開発したコマンドラインツールです。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai init](/ja/mod/openai/init.md) | 対話モードで設定を初期化する |
| [x openai --cfg](/ja/mod/openai/--cfg.md) | API キー、既定のプロキシなどの設定項目を管理する |
| [x openai --cur](/ja/mod/openai/--cur.md) | 現在のセッションの既定値を管理する |
| [x openai chat](/ja/mod/openai/chat.md) | OpenAI と会話する |
| [x openai audio](/ja/mod/openai/audio.md) | 音声をテキストに変換し、テキストを音声に変換する |
| [x openai image](/ja/mod/openai/image.md) | 画像を生成する |
| [x openai finetuning](/ja/mod/openai/finetuning.md) | ファインチューニングの管理 |
| [x openai embedding](/ja/mod/openai/embedding.md) | テキストのベクトル化 |
| [x openai model](/ja/mod/openai/model.md) | モデルの情報を取得する |
