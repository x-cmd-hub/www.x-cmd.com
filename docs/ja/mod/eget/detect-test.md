---
url: /ja/mod/eget/detect-test.md
---
# x eget detect-test

詳細出力でスコアリングアルゴリズムを実行（ダウンロードなし）

## 使用例

現在のシステムで ripgrep のスコアリング結果を表示

```sh
x eget detect-test burntsushi/ripgrep
```

linux/amd64 での cli/cli のスコアリングを表示

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## 使用方法

```sh
x eget detect-test [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 対象プラットフォーム（既定は現在のシステム） |
| `-t`, `--tag` |  | リリースのバージョタグを指定 |
