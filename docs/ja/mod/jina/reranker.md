---
url: /ja/mod/jina/reranker.md
---
# x jina reranker

ランカー（re-ranker）データを生成する

## 使用例

すべてのランカー（re-ranker）モデルを一覧表示する

```sh
x jina reranker model ls
```

'\n' を区切り文字として LICENSE ファイルを分割し、'how are you' のベクトル表現と最も類似する上位 3 文を探す

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

「how are you」の内容に最も類似しているのは、file a と file b のどちらか判定する

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | ランカー（re-ranker）モデルの管理 |
| [x jina reranker generate](#x-jina-reranker-generate) | ランカー（re-ranker）データを生成する |


### x jina reranker model

ランカー（re-ranker）モデルの管理


- **使用例**:

利用可能な埋め込みモデルを対話的に一覧表示する

```sh
x jina reranker model ls
```

リランカーモデルを jina-reranker-v1-base-en に設定する

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | 利用可能なすべてのランカー（re-ranker）モデルを一覧表示する |
| [x jina reranker model set](#x-jina-reranker-model-set) | ランカー（re-ranker）モデルを設定する |
| [x jina reranker model get](#x-jina-reranker-model-get) | 現在のランカー（re-ranker）モデルを取得する |


### x jina reranker model ls

利用可能なすべてのランカー（re-ranker）モデルを一覧表示する


- **使用方法**:

```sh
x jina reranker model ls
```

### x jina reranker model set

ランカー（re-ranker）モデルを設定する


- **使用方法**:

```sh
x jina reranker model set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x jina reranker model get

現在のランカー（re-ranker）モデルを取得する


- **使用方法**:

```sh
x jina reranker model get
```

### x jina reranker generate

ランカー（re-ranker）データを生成する


- **使用例**:

'\n' を区切り文字として LICENSE ファイルを分割し、'how are you' のベクトル表現と最も類似する上位 3 文を探す

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

「how are you」の内容に最も類似しているのは、file a と file b のどちらか判定する

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **使用方法**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-t`, `--top` | 表示する件数 |
| `--yml` | 結果を YAML 形式で出力する |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | クエリするデータ |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | 区切り文字 |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | 検索対象ファイル |


### x jina reranker generate -q

クエリするデータ


- **使用方法**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

区切り文字


- **使用方法**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

検索対象ファイル


- **使用方法**:

```sh
x jina reranker generate -f|--file <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルパス |
