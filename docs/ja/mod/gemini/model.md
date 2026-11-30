---
url: /ja/mod/gemini/model.md
---
# x gemini model

モデル情報を取得する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gemini model ls](#x-gemini-model-ls) | すべてのモデルを一覧表示する |
| [x gemini model ll](#x-gemini-model-ll) | モデルに関する情報を取得する |
| [x gemini model set](#x-gemini-model-set) | モデルを設定する |
| [x gemini model get](#x-gemini-model-get) | 現在のモデルを取得する |


### x gemini model ls

すべてのモデルを一覧表示する


- **使用方法**:

```sh
x gemini model ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 出力形式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x gemini model ll

モデルに関する情報を取得する


- **使用方法**:

```sh
x gemini model ll
```

### x gemini model set

モデルを設定する


- **使用方法**:

```sh
x gemini model set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル |


### x gemini model get

現在のモデルを取得する


- **使用方法**:

```sh
x gemini model get
```