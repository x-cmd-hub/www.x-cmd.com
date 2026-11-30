---
url: /ja/mod/moonshot/model.md
---
# x moonshot model

モデルの閲覧と管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | すべてのモデルを一覧表示する |
| [x moonshot model set](#x-moonshot-model-set) | モデルを設定する |
| [x moonshot model get](#x-moonshot-model-get) | 現在のモデルを取得する |


### x moonshot model ls

すべてのモデルを一覧表示する


- **使用方法**:

```sh
x moonshot model ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 出力形式<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

モデルを設定する


- **使用方法**:

```sh
x moonshot model set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | モデル<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

現在のモデルを取得する


- **使用方法**:

```sh
x moonshot model get
```