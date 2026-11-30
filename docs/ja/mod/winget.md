---
url: /ja/mod/winget.md
---
# x winget

WSL2 または Git Bash ターミナルからコマンドラインで winget インストーラーを呼び出し、Windows パッケージをすばやくインストール、更新、管理します

## 使用例

インストール済みのソフトウェアをすべて一覧表示

```sh
x winget ls
```

winget を使用して 7zip をインストールする

```sh
x winget install 7zip
```

イメージソースを中国の国内ミラーに設定する

```sh
x winget mirror set ustc
```

プロキシサーバーのパラメータを 127.0.0.1:8080 に設定する

```sh
x winget proxy use 127.0.0.1:8080
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x winget mirror](/ja/mod/winget/mirror.md) | winget のミラーソースを管理する |
| [x winget install](/ja/mod/winget/install.md) | 指定したアプリケーションをインストールする |
| [x winget proxy](/ja/mod/winget/proxy.md) | winget が使用する現在のプロキシの表示または変更 |
| [x winget ls](/ja/mod/winget/ls.md) | インストール済みのソフトウェアを一覧表示する |
| [x winget la](/ja/mod/winget/la.md) | インストール可能なソフトウェアを一覧表示する |
| [x winget ddgo](/ja/mod/winget/ddgo.md) | learn.microsoft.com と github.com/microsoft/winget-pkgs で関連情報を検索するために DuckDuckGo を使う |
| [x winget ddgoai](/ja/mod/winget/ddgoai.md) | DuckDuckGo と AI モジュールを使用して、learn.microsoft.com と github.com/microsoft/winget-pkgs から関連情報を要約・絞り込みします |
| [x winget --](/ja/mod/winget/--.md) | winget のネイティブコマンドを実行する |
