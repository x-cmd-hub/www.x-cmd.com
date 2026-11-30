---
url: /ja/mod/install/--run.md
---
# x install --run

インストールコマンドを実行してソフトウェアをインストールする（既定では対話式選択）

## 使用例

対話式で Git のインストールコマンドを選択して実行する

```sh
x install git
```

brew で jq を自動的にインストールする

```sh
x install --auto brew/jq
```

bun のインストール最適な方法を自動選択する

```sh
x install --auto best/bun
```

## 使用方法

```sh
x install --run [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェア名、または brew/jq、sys/git、best/bun のようなプレフィックス付き形式 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--auto` | プレフィックスに基づいて自動的に振り分ける（brew/*、apt/*、npm/*、sys/*、best/* など） |
