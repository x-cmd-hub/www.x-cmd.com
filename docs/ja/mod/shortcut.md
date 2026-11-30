---
url: /ja/mod/shortcut.md
---
# x shortcut

一度の設定で永続的に有効。ash、bash、csh、dash、elvish、fish、nu、xonsh などの主要シェルに対応しています。

`xd` で `x docker` を、`ll` で `ls -lah` を置き換えるように、短い名前を長いコマンドに割り当てられます。


::: tip
- ショートカットは YAML 設定ファイルに保存され、シェル固有のコードにコンパイルされます
- `x shortcut set --x-cmd <cmd>` で x-cmd 連携のショートカットを作成できます
- `x shortcut compile <shell>` でシェル固有のエイリアスコードを生成できます
- `x shortcut ls` ですべてのショートカットを表示できます
:::


## 使用例

xd を x docker のショートカットに設定する

```sh
x shortcut set --x-cmd docker xd
```

ll を ls -lah のショートカットに設定する

```sh
x shortcut set --cmd 'ls -lah' ll
```

すべてのショートカットを一覧表示する

```sh
x shortcut ls
```

人が読むやすい形式で設定を表示する

```sh
x shortcut get --format human <name>
```

mac のショートカットを削除する

```sh
x shortcut unset mac
```

mac のショートカットを有効にする

```sh
x shortcut enable mac
```

mac のショートカットを無効にする

```sh
x shortcut disable mac
```

ショートカット m を mcli に変更する

```sh
x shortcut rename m mcli
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shortcut set](/ja/mod/shortcut/set.md) | ショートカット名と、その終点となるコマンド文字列を設定する |
| [x shortcut unset](/ja/mod/shortcut/unset.md) | ショートカットを削除する |
| [x shortcut get](/ja/mod/shortcut/get.md) | ショートカット設定の内容を取得する |
| [x shortcut cat](/ja/mod/shortcut/cat.md) | ショートカット設定ファイルの内容を表示する |
| [x shortcut init](/ja/mod/shortcut/init.md) | 現在の環境で使用できるショートカットを初期化する |
| [x shortcut ls](/ja/mod/shortcut/ls.md) | すべてのショートカットを一覧表示する |
| [x shortcut rename](/ja/mod/shortcut/rename.md) | ショートカットの名前を変更する |
| [x shortcut disable](/ja/mod/shortcut/disable.md) | ショートカットを無効にする |
| [x shortcut enable](/ja/mod/shortcut/enable.md) | ショートカットを有効にする |
| [x shortcut compile](/ja/mod/shortcut/compile.md) | ショートカット設定をシェル固有のコードファイルにコンパイルする |
| [x shortcut default](/ja/mod/shortcut/default.md) | デフォルトのショートカット設定ファイルを使用するようにリセットする |
| [x shortcut default_merge](/ja/mod/shortcut/default_merge.md) | デフォルトのショートカット設定ファイルとマージする |
