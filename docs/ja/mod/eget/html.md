---
url: /ja/mod/eget/html.md
---
# x eget html

GitHub リリースページの HTML を解析してリリース情報を取得（API がレート制限されたときのフォールバック）


::: tip api.github.com がレート制限されている場合（未認証の 60 req/時間 のクォータを使い切ると）、download / use / snap の各パスは自動的にこの HTML スクレイピング経路にフォールバックします。
`x eget html <repo>` は API を経由せずにスクレーパーを直接呼び出すため、レート制限時に eget が実際に何を見ているかの診断に便利です。

コミュニティーの `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download` を再現しますが、複数リポジトリのページで誤マッチが起きないよう owner/repo をパターンに固定しています。

出力は API パスと同じ `{tag_name, assets[]}` 形式の JSON オブジェクトで、digest は空、size は 0 です（HTML ページでは公開されていません）。
:::


## 使用例

最新リリースを取得（API なし）

```sh
x eget html ljh-sh/zhhz
```

特定のタグを取得

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## 使用方法

```sh
x eget html [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | リリースのバージョ 태グを指定 |
