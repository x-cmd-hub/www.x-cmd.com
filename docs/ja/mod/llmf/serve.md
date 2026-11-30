---
url: /ja/mod/llmf/serve.md
---
# x llmf serve

OpenAI 互換 HTTP インターフェースを備えた API サーバーモードを起動する

## 使用例

例: API サーバーを起動する

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## 使用方法

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | モデルファイルのパスを指定する（GGUF 形式） |
| `--mmproj` &lt;FPATH&gt; |  | マルチモーダル投影モデル（LLaVA ビジョンモデル、GGUF 形式）のパスを指定する |
| `-p`, `--port` &lt;PORT&gt; |  | サーバーの待ち受けポートを設定する |
| `--host` &lt;IPADDR&gt; |  | サーバーの待ち受けアドレスを設定する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--nobrowser` | 起動時にブラウザを自動で開かない |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | ネイティブの llamafile サーバー引数を渡す |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | テキストの埋め込みを生成します。bge モデルシリーズが必要です |


### x llmf serve --

ネイティブの llamafile サーバー引数を渡す


- **使用方法**:

```sh
x llmf serve -- <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | llamafile --server の追加引数 |


### x llmf serve getembedding

テキストの埋め込みを生成します。bge モデルシリーズが必要です


- **使用方法**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 埋め込みを生成する対象テキスト文字列 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | ファイルからテキスト内容を読み取る |
