---
url: /ja/mod/root.md
---
# x root

x-cmd ルートディレクトリの管理

## 使用例

x-cmd ルートディレクトリが指している実際のパスを表示する

```sh
x root repoint
```

ルートインスタンスフォルダを ~/disk2/x-cmd-root へ移動する。元の ___X_CMD_ROOT パスはそれを指すシンボリックリンクのまま残る

```sh
x root repoint apply ~/disk2/x-cmd-root
```

repoint を元に戻し、ルートインスタンスフォルダをデフォルトパスに戻す

```sh
x root repoint revoke
```

x-cmd の主要な変数と対応するディレクトリパスをすべて一覧表示する

```sh
x root
```

dotconfig リンクを有効化して、設定を ~/.config/x-cmd-cfg へ移動する

```sh
x root dotconfig activate
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x root ls](/ja/mod/root/ls.md) | x-cmd の主要な変数と対応するディレクトリパスをすべて一覧表示する |
| [x root repoint](/ja/mod/root/repoint.md) | x-cmd ルートディレクトリ（`___X_CMD_ROOT`）の実際の指す先を管理する — ルートインスタンスフォルダを別の場所へ移動し、元の場所にはシンボリックリンクを残す |
| [x root dotconfig](/ja/mod/root/dotconfig.md) | chezmoi などのツールによるグローバル同期を簡単にするため、x-cmd のモジュール設定を ~/.config に対応させる |
