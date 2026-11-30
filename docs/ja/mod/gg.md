---
url: /ja/mod/gg.md
---
# x gg

Google Gemini AI を使ってウェブを検索します。Google 検索と AI 生成の回答を組み合わせます。

複数の出力形式（Markdown、生テキスト）、出典の引用、モデルの選択に対応しています。

結果は既定で 1 時間キャッシュされます。


::: tip 出力モード：
--md: Markdown 形式（TTY ではデフォルト）

--raw: 書式なしのプレーンテキスト

--source: 出典 URL を含める（デフォルトは並行モード）

--source-detail: 出典と内容プレビューを含める

--source-raw: 出典 URL のみ含める

--no-source: 出典 URL を付けない



モデル: gemini-2.5-pro、gemini-2.5-flash、gemini-2.0-flash

プロバイダー: gemini（デフォルト）、hub
:::


## 使用例

例: x-cmd の紹介を検索する

```sh
x gg "What is x-cmd?"
```

例: 出典 URL を表示せずに検索する

```sh
x gg --no-source "Who won the euro 2024?"
```

例: Markdown 形式の回答を取得する

```sh
x gg --md "Explain quantum computing"
```

例: 書式なしの生テキスト出力を取得する

```sh
x gg --raw "Current bitcoin price"
```

例: 出典 URL を表示して検索する

```sh
x gg --source "Latest AI news"
```

例: 詳細な出典コンテンツ付きで検索する

```sh
x gg --source-detail "Python tutorial"
```

例: 複雑な質問には特定のモデルを使う

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

例: 迅速な応答のために flash モデルを使う

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

例: キャッシュ時間を 5 分に設定する

```sh
x gg --cache-time 5m "Weather today"
```

例: 安定したコンテンツにはキャッシュ時間を 1 日に設定する

```sh
x gg --cache-time 1d "Historical facts"
```

例: エンタープライズ検索に hub プロバイダーを使う

```sh
x gg --provider hub "Enterprise search"
```

例: テキストを gg にパイプで渡して解説させる

```sh
echo "Explain this code" | x gg --md
```

## 使用方法

```sh
x gg <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索クエリまたは依頼内容 |
