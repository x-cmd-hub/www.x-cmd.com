---
url: /ja/mod/openai/model.md
---
# x openai model

モデルの情報を取得する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | すべてのモデルを一覧表示する |
| [x openai model ll](#x-openai-model-ll) | モデルの詳細情報を取得する |
| [x openai model set](#x-openai-model-set) | デフォルトモデルを設定する |
| [x openai model get](#x-openai-model-get) | 現在有効なモデルを取得する |


### x openai model ls

すべてのモデルを一覧表示する


- **使用方法**:

```sh
x openai model ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 出力形式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

モデルの詳細情報を取得する


- **使用方法**:

```sh
x openai model ll
```

### x openai model set

デフォルトモデルを設定する


- **使用方法**:

```sh
x openai model set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 設定するモデル |


### x openai model get

現在有効なモデルを取得する


- **使用方法**:

```sh
x openai model get
```