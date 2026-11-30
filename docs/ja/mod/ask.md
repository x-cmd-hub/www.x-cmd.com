---
url: /ja/mod/ask.md
---
# x ask

AI にリクエストを送信して回答を取得します。



特徴：
- 余分な説明や思考過程をフィルタリングし、純粋な結果のみを出力します
- コード生成、テキスト処理、質問応答などさまざまな場面に対応します


::: tip ベストプラクティス：
1. 直接的な結果を得るため、リクエストを具体的に記述する
2. コードを要求する場合はプログラミング言語を明示する
3. 失敗時は非ゼロの終了コードを返すので、スクリプトと併用できる
:::


## 使用例

例: AI に説明を求める

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

例: Python コードを生成する

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

例: Conventional Commits 形式のコミットメッセージを生成する

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

例: テキストを翻訳し、訳文のみを出力する

```sh
x ask "Translate 'hello world' into French, output translation only"
```

例: 長いテキストを箇条書きに要約する

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## 使用方法

```sh
x ask
```