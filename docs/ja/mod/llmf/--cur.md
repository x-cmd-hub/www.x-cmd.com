---
url: /ja/mod/llmf/--cur.md
---
# x llmf --cur

現在のセッションのデフォルト値管理（一時的な上書き）

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x llmf --cur set](#x-llmf-cur-set) | 現在のセッションのデフォルト値を設定する |


### x llmf --cur set

現在のセッションのデフォルト値を設定する


- **使用方法**:

```sh
x llmf --cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x llmf --cur set model=](#x-llmf-cur-set-model) | デフォルトモデルを設定する |
| [x llmf --cur set endpoint=](#x-llmf-cur-set-endpoint) | API エンドポイントを設定する |


### x llmf --cur set model=

デフォルトモデルを設定する


- **使用方法**:

```sh
x llmf --cur set model=
```

### x llmf --cur set endpoint=

API エンドポイントを設定する


- **使用方法**:

```sh
x llmf --cur set endpoint=
```