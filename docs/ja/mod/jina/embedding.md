---
url: /ja/mod/jina/embedding.md
---
# x jina embedding

ベクトルでテキストの意味を表現する

## 使用例

'how are you' という文字列のベクトルデータを生成する

```sh
x jina embed generate how are you
```

'license file' という文字列のベクトルデータを生成する

```sh
x jina embed generate --file license
```

ストリーミングで "how are you" 文字列のベクトルデータを生成する

```sh
echo how are you | x jina embed generate -
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | 埋め込みモデルの管理 |
| [x jina embedding generate](#x-jina-embedding-generate) | 埋め込みデータを生成する |


### x jina embedding model

埋め込みモデルの管理


- **使用例**:

利用可能な埋め込みモデルを対話的に一覧表示する

```sh
x jina embed model ls
```

埋め込みモデルを jina-embeddings-v2-base-en に設定する

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | 利用可能なすべての埋め込みモデルを一覧表示する |
| [x jina embedding model set](#x-jina-embedding-model-set) | 埋め込みモデルを設定する |
| [x jina embedding model get](#x-jina-embedding-model-get) | 現在の埋め込みモデルを取得する |


### x jina embedding model ls

利用可能なすべての埋め込みモデルを一覧表示する


- **使用方法**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

埋め込みモデルを設定する


- **使用方法**:

```sh
x jina embedding|embed model set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x jina embedding model get

現在の埋め込みモデルを取得する


- **使用方法**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

埋め込みデータを生成する


- **使用例**:

'how are you' という文字列のベクトルデータを生成する

```sh
x jina embed generate how are you
```

'license file' という文字列のベクトルデータを生成する

```sh
x jina embed generate --file license
```

- **使用方法**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-d`, `--data` |  | 埋め込みデータを生成するテキスト |
| `-f`, `--file` |  | ファイルの内容を埋め込みデータを生成するテキストとして使う |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yml` | 結果を YAML 形式で出力する |
