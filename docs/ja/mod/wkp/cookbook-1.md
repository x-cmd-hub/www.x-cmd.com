---
url: /ja/mod/wkp/cookbook-1.md
---

# x wkp - Wikipedia 検索と情報抽出

`x wkp` モジュールは、Wikipedia を検索して情報を抽出するための便利なコマンド群を提供します。複数の検索方法と出力形式に対応し、独自のプロキシや API エンドポイントも指定できます。

## 初回設定

初めて使うときは、`init` コマンドで対話的に初期設定しておくとよいでしょう:

```bash
x wkp init
```

このコマンドは、ネットワークプロキシ (任意) と API エンドポイント (任意) の設定を手引きします。手動で設定する場合は `--cfg` コマンドも使えます:

```bash
# プロキシを設定
x wkp --cfg proxy=http://your_proxy:port

# API エンドポイントを設定 (任意)
x wkp --cfg endpoint=https://your_api_endpoint
```

現在のセッション設定を確認する:

```bash
x wkp --cfg cat
```

現在のセッション設定を消去して既定値に戻す:

```bash
x wkp --cfg clear
```

## Wikipedia のページを検索する

`search` コマンドで、タイトルから Wikipedia のページを検索します:

```bash
x wkp search OpenAI
```

このコマンドは既定でテキスト形式で検索結果を表示します。`-j` や `-y` パラメータを使うと JSON や YAML 形式で出力できます:

```bash
# JSON 形式で出力
x wkp search -j OpenAI

# YAML 形式で出力
x wkp search -y OpenAI

# CSV 形式で出力
x wkp search --csv OpenAI

# 対話的な UI で表示
x wkp search --app OpenAI
```

## ページの抜粋を取得する

`extract` コマンドで、指定した Wikipedia ページの抜粋を取得します:

```bash
x wkp extract OpenAI
```

`-j` や `-y` パラメータで出力形式を変えることもできます:

```bash
# JSON 形式で出力
x wkp extract -j OpenAI

# YAML 形式で出力
x wkp extract -y OpenAI
```

## 検索候補を取得する

`suggest` コマンドで、Wikipedia の検索候補を取得します:

```bash
x wkp suggest OpenAI
```

## DuckDuckGo 検索を使う

`ddgo` コマンドで、DuckDuckGo と Wikipedia 検索を組み合わせます:

```bash
x wkp ddgo: OpenAI
```

DuckDuckGo を使って "OpenAI" に関連する Wikipedia の情報を検索します。

## Wikipedia のページを開く

`open` コマンドで、検索した Wikipedia のページを既定のブラウザで開きます:

```bash
x wkp open OpenAI
```

## クイック検索と抜粋

`hop` コマンドでページタイトルをすばやく検索し、最初の一致結果の抜粋を出力します:

```bash
x wkp hop OpenAI
```

## セッションの既定値の管理

`--cur` コマンドで、現在のセッションの既定値を管理します:

```bash
# プロキシを設定
x wkp --cur set proxy=http://your_proxy:port

# API エンドポイントを設定 (任意)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp はテキスト、JSON、YAML、CSV、対話的な UI など複数の出力形式に対応しています
:::

## まとめ

`x wkp` モジュールは Wikipedia とやり取りするための強力なツール群を提供します。柔軟なコマンドと設定オプションにより、Wikipedia の情報を容易に検索、抽出、閲覧できます。詳しくはホームページをご覧ください: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
