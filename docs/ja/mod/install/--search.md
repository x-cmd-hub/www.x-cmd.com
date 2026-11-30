---
url: /ja/mod/install/--search.md
---
# x install --search

[実験的機能] 複数のパッケージソースやスキルプラットフォームを横断してソフトウェアとスキルを検索する

## 使用例

すべてのソースから「ppt」に一致するソフトウェアとスキルを検索する

```sh
x install --search ppt
```

パッケージソース内から PDF 関連ソフトウェアのみを検索する

```sh
x install --search --package pdf
```

スキルプラットフォーム内から PPT 関連スキルのみを検索する

```sh
x install --search --skill ppt
```

検索し、結果を JSON 形式で出力する

```sh
x install --search --json ppt
```

## 使用方法

```sh
x install --search [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索キーワード |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--package` | パッケージソースのみを検索する（apt、brew、pixi、npm など） |
| `--skill` | スキルプラットフォームのみを検索する（skills.sh、clawhub.ai など） |
| `--json` | JSON 形式で出力する（AI エージェント向け） |
| `--tsv` | TSV 形式で出力する |
| `--csv` | CSV 形式で出力する |
