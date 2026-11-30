---
url: /ja/mod/openai/image.md
---
# x openai image

画像を生成する

## 使用例

犬の画像を生成する

```sh
x openai image create --prompt "a dog"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai image create](#x-openai-image-create) | プロンプトから画像を作成する |
| [x openai image edit](#x-openai-image-edit) | 編集した、または拡張した画像を作成する |
| [x openai image variation](#x-openai-image-variation) | 指定した画像のバリアントを作成する |


### x openai image create

プロンプトから画像を作成する


- **使用例**:

可愛い猫3匹の画像を作成する

```sh
x openai image create --prompt "three lovely cats, yellow, gray, white"
```

- **使用方法**:

```sh
x openai image create
```

### x openai image edit

編集した、または拡張した画像を作成する


- **使用方法**:

```sh
x openai image edit
```

### x openai image variation

指定した画像のバリアントを作成する


- **使用方法**:

```sh
x openai image variation
```