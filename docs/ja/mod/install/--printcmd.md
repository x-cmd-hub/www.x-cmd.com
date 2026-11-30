---
url: /ja/mod/install/--printcmd.md
---
# x install --printcmd

ソフトウェアのインストールコマンドのみを表示する（実行はしない）

## 使用例

bun のインストールコマンドを表示する

```sh
x install --printcmd bun
```

bun のインストールコマンドを JSON 形式で出力する

```sh
x install --printcmd --json bun
```

## 使用方法

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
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
