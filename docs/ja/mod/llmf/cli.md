---
url: /ja/mod/llmf/cli.md
---
# x llmf cli

迅速なテキスト生成のためのコマンドラインインターフェースモード

## 使用例

例: コマンドラインでの迅速なテキスト生成

```sh
x llmf cli -p 'Write a story about llamafile'
```

## 使用方法

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | モデルファイルのパスを指定する（GGUF 形式） |
| `--mmproj` &lt;FPATH&gt; |  | マルチモーダル投影モデル（LLaVA ビジョンモデル）のパスを指定する |
| `-p`, `--prompt` &lt;STRING&gt; |  | テキスト生成のプロンプトを設定する |
| `-t`, `--temp` &lt;N&gt; |  | 生成温度（ランダム性の度合い）を設定する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--stdin` | stdin から内容を読み取り、プロンプトに追記する |
| `-`, `--edit` | 対話型エディタでプロンプトを編集する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | ネイティブの llamafile CLI 引数を渡す |


### x llmf cli --

ネイティブの llamafile CLI 引数を渡す


- **使用方法**:

```sh
x llmf cli -- <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | llamafile --cli の追加引数 |
