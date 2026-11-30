---
url: /ja/mod/tmp.md
---
# x tmp

クロスプラットフォーム対応の 임시ファイル・ディレクトリ管理ツール。

临时パスの取得、一時ファイル/ディレクトリの作成、一時ルートの設定に対応しています。

システムの一時ディレクトリ（$TMPDIR）を自動的に識別し、クロスプラットフォームの互換性を確保します。


::: tip デフォルトではシステムの環境変数 $TMPDIR を一時ディレクトリとして使用します。
`x tmp root set <path>` でカスタムの一時ルートを設定できます。

`x tmp root` または `x tmp root get` で現在の設定を確認できます。



**開発者向け**: サフィックス `_` が付くサブコマンド（path_, mkdir_, mkfile_, root_）は内部用の高速版で、

結果を stdout ではなく `x_` 変数に保存するため、スクリプトでの再利用に適しています。

オーバーヘッドを抑えるため、ヘルプや補完には対応していません。
:::


## 使用例

例: システムの一時ディレクトリのパスを取得する

```sh
x tmp path
```

例: サブパスの完全な一時パスを取得する

```sh
x tmp path myapp/logs
```

例: 現在の一時ルートを表示する（デフォルトは get）

```sh
x tmp root
```

例: 現在の一時ルートディレクトリを取得する

```sh
x tmp root get
```

例: カスタムの一時ルートディレクトリを設定する

```sh
x tmp root set /var/tmp
```

例: 一時ディレクトリ内にサブディレクトリを作成する

```sh
x tmp mkdir mydir
```

例: ランダムなサフィックス付きの一時ディレクトリを作成する

```sh
x tmp mkdir --prefix myapp
```

例: 一時ディレクトリ内に空ファイルを作成する

```sh
x tmp mkfile myfile.txt
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tmp path](/ja/mod/tmp/path.md) | 一時ディレクトリのパスを取得（サブパス指定可） |
| [x tmp mkfile](/ja/mod/tmp/mkfile.md) | 一時ディレクトリ内に空ファイルを作成する |
| [x tmp mkdir](/ja/mod/tmp/mkdir.md) | 一時サブディレクトリを作成。--prefix でランダムなサフィックス付きも作成可能 |
| [x tmp root](/ja/mod/tmp/root.md) | 一時ルートの管理（デフォルトは get） |
