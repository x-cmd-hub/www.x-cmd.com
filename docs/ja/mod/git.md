---
url: /ja/mod/git.md
---
# x git

Git 分散型バージョン管理システムの強化モジュール。

ブランチ管理、設定管理、部分リポジトリ管理、同期操作などの強化機能を提供し、

GitHub/GitLab などのプラットフォームとの連携にも対応します。



**主な特徴:**
- クイッククローン: :gh/:gt/:gl の短縮名に対応し、オーナーを自動補完
- ブランチ強化: ブランチの作成・複製・削除を高速に実行
- 部分リポジトリ: 大規模リポジトリの sparse-checkout 管理
- バッチ操作: 複数のリポジトリに対して push/pull/track を一括実行
- サービスプロバイダ: 中国のネットワークに最適化されたプロキシ設定


::: tip **クローンのショートカット:**
- `x git clone :gh/user/repo` → GitHub リポジトリをクローン
- `x git clone :gt/user/repo` → Gitee リポジトリをクローン
- `x git clone repo` → デフォルトの所有者を補完してクローン



**cl と clone の違い:**
- `cl`: 軽量クローン。LFS の大きなファイルをスキップし、素早く閲覧するのに向きます
- `clone`: 全オプション対応の完全クローン。クローン後に自動で gitconfig を適用します



**よく使うショートカット:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = 強化された commit コマンド
- `x git pp` = `git pull && git push`
:::


## 使用例

例: GitHub リポジトリをクローン（:gh ショートカットを使用）

```sh
x git clone :gh/x-cmd/x-cmd
```

例: Gitee リポジトリをクローン（:gt ショートカットを使用）

```sh
x git clone :gt/x-cmd/x-cmd
```

例: 軽量クローン、LFS の大きなファイルをスキップ

```sh
x git cl :gh/x-cmd/x-cmd
```

例: ワーキングツリーの状態を表示

```sh
x git status
```

例: すべてのファイルを追加してコミット

```sh
x git a && x git ac 'fix: bug'
```

例: すべてのブランチを一覧表示

```sh
x git branch ls
```

例: スパースクローン、最上位ディレクトリのみ取得

```sh
x git part clone :gh/x-cmd/x-cmd
```

例: 中国のネットワーク最適化用のプロキシを設定

```sh
x git sp setup localhost:9999
```
## はじめに



git モジュールは git コマンドの上に成り立ち、より豊かな機能を提供して、コマンドラインで git を使うときの体験を向上させます。


- **整合性**: git モジュールは git コマンドの使い方をそのまま引き継ぎ、ネイティブの git コマンドとの整合性を保っています。
- **手軽さ**: 補足として追加したコマンドは簡潔で読みやすい設計を旨とし、対話式ターミナルの補完機能と組み合わせることで、よくある複合的な操作や情報の取得を身軽に行えるようにします。

## 使用方法

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `git` コマンドとそのオプションを拡張 |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | 指定したパスで git を起動したかのように実行 |
| `-c` &lt;name=value&gt; |  | 構成パラメータをコマンドに渡す |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--paginate`, `-p` | 出力をページャーに渡す |
| `--no-pager`, `-P` | 出力をページャーに渡さない |
| `--no-replace-objects` | 置換用 ref で git オブジェクトを置き換えない |
| `--bare` | $PWD をリポジトリとして使用 |
| `--version` | バージョン情報を表示 |
| `--man-path` | このバージョンの Git のマニュアルパスを表示して終了 |
| `--info-path` | インストールされた info ファイルのパスを表示して終了 |
| `--help`, `-h` | ヘルプメッセージを表示 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x git sp](/ja/mod/git/sp.md) | 主に中国国内からの Bitbucket・Codeberg・GitHub・GitLab へのアクセスを最適化するためのものです。短縮名の設定とプロキシ設定を含みます |
| [x git b](/ja/mod/git/b.md) | 強化されたブランチマネージャー |
| [x git cfg](/ja/mod/git/cfg.md) | git 設定マネージャー |
| [x git part](/ja/mod/git/part.md) | 部分リポジトリ管理 |
| [x git si](/ja/mod/git/si.md) | コミットしてからプッシュする |
| [x git ci](/ja/mod/git/ci.md) | リポジトリの変更を記録し、必要に応じて AI がコミットメッセージを生成します |
| [x git co](/ja/mod/git/co.md) | ブランチの切り替え、またはワーキングツリーのファイル復元 |
| [x git cl](/ja/mod/git/cl.md) | 軽量クローン、LFS の大きなファイルをスキップ (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/ja/mod/git/clone.md) | 全オプション対応の完全クローン。クローン後に自動で gitconfig を適用します |
| [x git a](/ja/mod/git/a.md) | `git add` の短縮エイリアス。 ファイルの内容をインデックスに追加します |
| [x git ac](/ja/mod/git/ac.md) | `git add . && git commit -m` の短縮エイリアス |
| [x git ss](/ja/mod/git/ss.md) | `git status -s` の短縮エイリアス。 ワーキングツリーの状態を短い形式で出力します |
| [x git s](/ja/mod/git/s.md) | ワーキングツリーの状態を表示（デフォルトのサブコマンド） |
| [x git sm](/ja/mod/git/sm.md) | `git submodule` の短縮エイリアス。 サブモジュールの初期化・更新・検査を行います |
| [x git st](/ja/mod/git/st.md) | `git subtree` の短縮エイリアス。 サブツリー参照の管理 |
| [x git pullr](/ja/mod/git/pullr.md) | リモートリポジトリと同期 있도록ローカルリポジトリを更新します |
| [x git pushr](/ja/mod/git/pushr.md) | ローカルリポジトリの変更を指定したリモートリポジトリにプッシュします |
| [x git sy](/ja/mod/git/sy.md) | git 同期アクション |
| [x git last](/ja/mod/git/last.md) | 最新のログ情報を出力 |
| [x git unadd](/ja/mod/git/unadd.md) | 現在の HEAD を指定した状態に戻します |
| [x git is](/ja/mod/git/is.md) | git の状態を判定 |
| [x git meta](/ja/mod/git/meta.md) | git メタ情報の取得ツール |
| [x git rootout](/ja/mod/git/rootout.md) | 指定したファイルとその git の履歴をすべて削除 |
| [x git track](/ja/mod/git/track.md) | リモートブランチを追跡して接続 |
| [x git update](/ja/mod/git/update.md) | リモートリポジトリを取得またはクローン |
| [x git backup](/ja/mod/git/backup.md) | 現在のリポジトリを別のリポジトリにバックアップ |
| [x git all](/ja/mod/git/all.md) | git バッチ操作 |
| [x git pupu](/ja/mod/git/pupu.md) | git pull と git push |
| [x git push](/ja/mod/git/push.md) | ブランチをプッシュ |
| [x git pull](/ja/mod/git/pull.md) | 現在のブランチをプル |
| [x git c](/ja/mod/git/c.md) | 現在のリポジトリの共同作業者管理 |
| [x git i](/ja/mod/git/i.md) | 現在のリポジトリの issue 管理 |
| [x git pr](/ja/mod/git/pr.md) | 現在のリポジトリの PR 管理 |
| [x git info](/ja/mod/git/info.md) | 現在のリポジトリ情報を表示 |
| [x git lz](/ja/mod/git/lz.md) | lazygit の GUI でコミット・マージ・プッシュおよびブランチの表示や切り替えを行う |
