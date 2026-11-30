---
url: /ja/mod/install/--printinfo.md
---
# x install --printinfo

ソフトウェアの詳細情報とすべてのインストール方法を表示する（実行はしない）

## 使用例

bun の詳細情報とすべてのインストール方法を表示する

```sh
x install --printinfo bun
```

bun の詳細情報とすべての方法を JSON 形式で出力する

```sh
x install --printinfo --json bun
```

## 使用方法

```sh
x install --printinfo|--cat [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 問い合わせるソフトウェア名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | JSON 形式で出力する（AI エージェント向け） |
| `--yml` | YAML 形式で出力する |
