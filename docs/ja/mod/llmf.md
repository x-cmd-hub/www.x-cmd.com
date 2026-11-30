---
url: /ja/mod/llmf.md
---
# x llmf

llamafile を基盤としてローカルで大規模言語モデルを実行。依存関係不要、設定不要。



主な機能:
- OpenAI 互換インターフェースを持つローカル API サーバー (serve) を起動
- 迅速なテキスト生成を行うコマンドラインモード (cli)
- 複数ターンの会話に対応した対話型チャット (chat)
- ダウンロード/インポート/エクスポート/照会に対応したモデル管理 (model)
- トークン数を解析するテキストのトークン化 (tokenize)



対応形式: GGUF、llamafile


::: tip 使用上のヒント:
1. 初回は 'x llmf init' を実行して対話的に設定します
2. 'x llmf serve --nobrowser' で API サービスを開始します
3. ターミナルで '@l' ショートカットを使ってチャットします
4. モデルは ~/.x-cmd/data/llmf/model/ に保存されます
:::


## 使用例

例: 対話型の初期化

```sh
x llmf init
```

例: API サーバーを起動する

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

例: コマンドラインでの迅速なテキスト生成

```sh
x llmf cli -p 'Write a Python function'
```

例: ローカルモデルの一覧

```sh
x llmf model ls
```

例: 指定したモデルをダウンロードする

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# はじめに



llmf (LLM file) は、よく使われる大規模言語モデルをダウンロードして管理するためのツールで、目的は次のとおりです:


- 大規模言語モデルをダウンロードして管理する
- llamafile を使って LLM を動かす (llama.cpp はバックエンドサービスとクライアント実行の両方のモードを提供している)
- catai のような他のローカル言語モデルランナー向けにモデルを提供する



TODO:


- ユーザーのローカルグラフィックスカードのハードウェア状況に合わせた最適な llama.cpp のバージョンをダウンロードする

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x llmf serve](/ja/mod/llmf/serve.md) | OpenAI 互換 HTTP インターフェースを備えた API サーバーモードを起動する |
| [x llmf cli](/ja/mod/llmf/cli.md) | 迅速なテキスト生成のためのコマンドラインインターフェースモード |
| [x llmf chat](/ja/mod/llmf/chat.md) | OpenAI 互換 API による複数ターンの会話用のチャットモード |
| [x llmf model](/ja/mod/llmf/model.md) | ダウンロード、インポート、エクスポート、クエリに対応したローカルモデル管理 |
| [x llmf tokenize](/ja/mod/llmf/tokenize.md) | テキストのトークン化、トークン数と詳細の分析 |
| [x llmf init](/ja/mod/llmf/init.md) | デフォルトモデルと設定のための対話型初期化ウィザード |
| [x llmf --cfg](/ja/mod/llmf/--cfg.md) | 永続的な設定のための構成管理 |
| [x llmf --cur](/ja/mod/llmf/--cur.md) | 現在のセッションのデフォルト値管理（一時的な上書き） |
