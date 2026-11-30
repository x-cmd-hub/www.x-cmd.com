---
url: /ja/mod/openai/embedding.md
---
# x openai embedding

テキストのベクトル化

## 使用例

text-embedding-ada-002 モデルで埋め込みベクトルを生成する

```sh
x openai embedding create --input "x-cmd" --model "text-embedding-ada-002"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai embedding create](#x-openai-embedding-create) | 入力テキストを表す埋め込みベクトルを作成します |


### x openai embedding create

入力テキストを表す埋め込みベクトルを作成します


- **使用方法**:

```sh
x openai embedding create
```