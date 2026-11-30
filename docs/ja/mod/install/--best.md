---
url: /ja/mod/install/--best.md
---
# x install --best

優先度に基づいて最適なインストール方法を自動選択する

## 使用例

bun のインストール最適な方法を自動選択する

```sh
x install --best bun
```

bun の最適なインストールコマンドを表示する（実行はしない）

```sh
x install --best --printcmd bun
```

brew を優先して bun をインストールし、フォールバックとして xpkg を使う

```sh
x install --best --priority brew,xpkg bun
```

最適な方法を使って一括インストールする

```sh
x install --best bun vim
```

## 使用方法

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | インストールするソフトウェア名 |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | カンマ区切りのツール優先度リスト（例: brew,apt,uv） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--printcmd`, `--dry-run` | 最適なインストールコマンドを表示する（実行はしない） |
