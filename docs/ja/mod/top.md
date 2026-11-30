---
url: /ja/mod/top.md
---
# x top

強化されたインタラクティブなUIでプロセスの情報をリアルタイムに表示します。

利用可能な場合は自動的に bottom (btm) を使用し、より良い可視化を実現します。

TTY 環境以外ではシステムの top コマンドにフォールバックします。


::: tip インタラクティブモードでは bottom が自動的にダウンロードされます。アンインストールしたい場合は 'x env gc bottom' コマンドを使用してください。
bottom の詳細については https://x-cmd.com/pkg/bottom をご覧ください。
:::


## 使用例

例: bottom でインタラクティブなプロセスビューアを起動する

```sh
x top
```

例: bottom プロセスビューアを明示的に起動する

```sh
x top btm
```

例: システムの top コマンドを直接実行する

```sh
x top --
```

例: bottom をベーシックモードで起動する

```sh
x top btm --basic
```

例: 出力がパイプされているかを検出し、システム top にフォールバックする

```sh
echo test | x top
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x top btm](/ja/mod/top/btm.md) | bottom プロセスビューアを起動する |
| [x top --](/ja/mod/top/--.md) | システムの top コマンドを直接実行する |
