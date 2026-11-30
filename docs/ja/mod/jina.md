---
url: /ja/mod/jina.md
---
# x jina

jina.ai 用の CLI。ウェブサイトのコンテンツ取得、ベクトルデータの生成などを提供します。


::: tip
- Jina の API キーを取得: https://jina.ai/embeddings/#apiform
- 対話環境では `x jina init` で設定を初期化します。設定はローカルに保存されます。
- `x jina --cfg apikey=<apikey>` を実行して API キーを追加します。
:::


## 使用例

x-cmd ウェブサイトの内容を取得し、Markdown 形式で返す。'x jina reader https://x-cmd.com' の短縮形です

```sh
x jina https://x-cmd.com
```

x-cmd ウェブサイトの内容を取得し、HTML 形式で返す

```sh
x jina reader --html https://x-cmd.com
```

すべての埋め込みモデルを一覧表示する

```sh
x jina embed model ls
```

'how are you' という文字列のベクトルデータを生成する

```sh
x jina embed generate how are you
```

'license file' という文字列のベクトルデータを生成する

```sh
x jina embed generate --file ./license
```

ストリーミングで "how are you" 文字列のベクトルデータを生成する

```sh
echo how are you | x jina embed generate -
```

'\n' を区切り文字として LICENSE ファイルを分割し、'how are you' のベクトル表現と最も類似する上位 3 文を探す

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

「how are you」の内容に最も類似しているのは、file a と file b のどちらか判定する

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

すべてのランカー（re-ranker）モデルを一覧表示する

```sh
x jina reranker model ls
```
## はじめに



jina.ai 会社のインターフェースをもとに、jina モジュールは主に次の機能を提供します:


- Web Reader
- Text Embedding
- Information rerank



## 主な特徴

jina モジュールの Reader 機能により、大きな AI モデルにはウェブサイトの内容を便利かつリアルタイムに取得する力を与えています。

llmf や ollama のようなローカルモデルでも、ChatGPT、Kimi、Gemini のようなクラウドモデルでも、ウェブサイトの内容を取得してリアルタイムに処理できます。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x jina init](/ja/mod/jina/init.md) | 対話モードで設定を初期化する |
| [x jina --cfg](/ja/mod/jina/--cfg.md) | apikey などの設定項目を管理する |
| [x jina embedding](/ja/mod/jina/embedding.md) | ベクトルでテキストの意味を表現する |
| [x jina reranker](/ja/mod/jina/reranker.md) | ランカー（re-ranker）データを生成する |
| [x jina reader](/ja/mod/jina/reader.md) | ウェブサイトのデータを取得する |
| [x jina search](/ja/mod/jina/search.md) | ウェブ上でクエリを検索し、上位 5 件の結果を返す |
