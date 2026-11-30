---
url: /ja/mod/llmf/model.md
---
# x llmf model

ダウンロード、インポート、エクスポート、クエリに対応したローカルモデル管理

## 使用例

例: ダウンロード済みのローカルモデル一覧

```sh
x llmf model ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | デフォルトモデルの設定を管理する |
| [x llmf model ls](#x-llmf-model-ls) | ローカルにダウンロード済みのモデル一覧 |
| [x llmf model la](#x-llmf-model-la) | ダウンロード可能なすべてのモデルを対話的に閲覧（TUI インターフェース） |
| [x llmf model info](#x-llmf-model-info) | モデルの詳細情報を表示する |
| [x llmf model which](#x-llmf-model-which) | モデルのローカル保存パスを照会する |
| [x llmf model download](#x-llmf-model-download) | リポジトリから指定したモデルをダウンロードする |
| [x llmf model export](#x-llmf-model-export) | ローカルモデルを指定したディレクトリにエクスポートする |
| [x llmf model import](#x-llmf-model-import) | 外部の GGUF ファイルをローカルモデルとしてインポートする |
| [x llmf model remove](#x-llmf-model-remove) | ローカルにダウンロード済みのモデルを削除する |


### x llmf model default

デフォルトモデルの設定を管理する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | 現在のデフォルトモデルを表示する |
| [x llmf model default set](#x-llmf-model-default-set) | デフォルトモデルを設定する |


### x llmf model default get

現在のデフォルトモデルを表示する


- **使用方法**:

```sh
x llmf model default get
```

### x llmf model default set

デフォルトモデルを設定する


- **使用方法**:

```sh
x llmf model default set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x llmf model ls

ローカルにダウンロード済みのモデル一覧


- **使用方法**:

```sh
x llmf model ls
```

### x llmf model la

ダウンロード可能なすべてのモデルを対話的に閲覧（TUI インターフェース）


- **使用方法**:

```sh
x llmf model la
```

### x llmf model info

モデルの詳細情報を表示する


- **使用方法**:

```sh
x llmf model info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x llmf model which

モデルのローカル保存パスを照会する


- **使用方法**:

```sh
x llmf model which <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x llmf model download

リポジトリから指定したモデルをダウンロードする


- **使用方法**:

```sh
x llmf model download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |


### x llmf model export

ローカルモデルを指定したディレクトリにエクスポートする


- **使用例**:

ローカルの llava/llama-3-8b-v1_1/int4.gguf モデルを対象ディレクトリにエクスポートする

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **使用方法**:

```sh
x llmf model export <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |
| `#2` | 対象ディレクトリのパス |


### x llmf model import

外部の GGUF ファイルをローカルモデルとしてインポートする


- **使用例**:

ソースファイルをローカルモデル llava/llama-3-8b-v1_1/int4.gguf としてインポートする

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **使用方法**:

```sh
x llmf model import <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソースファイルのパス |
| `#2` | 対象モデル名 |


### x llmf model remove

ローカルにダウンロード済みのモデルを削除する


- **使用方法**:

```sh
x llmf model remove <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル名 |
