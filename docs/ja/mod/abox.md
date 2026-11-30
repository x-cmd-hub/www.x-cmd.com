---
url: /ja/mod/abox.md
---
# x abox

abox は AI エージェントの Docker コンテナを管理するコマンドラインツールです。

コンテナの起動・停止・再起動をすばやく行えるほか、

tmux、ssh、exec などでコンテナと対話できます。

AI プログラミングエージェント (Claude Code、Codex、OpenCode など) のローカル開発とテストに適しています。


::: tip クイックスタート：
1. コンテナを起動: `x abox start`
2. コンテナに接続し、claude という名前の tmux セッションを開く: `x abox tmux :claude`
3. コンテナを停止: `x abox stop`
:::


## 使用例

デフォルトのコンテナを起動する（SSH なし）

```sh
x abox start
```

SSH 付き（ランダムパスワード）でコンテナを起動する

```sh
x abox start --pass - --port 2222
```

SSH キーで名前付きコンテナを起動する

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

デフォルトのコンテナを削除する

```sh
x abox rm
```

すべての abox コンテナを一覧表示する

```sh
x abox ls
```

tmux 経由でデフォルトのコンテナに接続する

```sh
x abox t
```

コンテナ内で 'claude' という名前の tmux セッションを開始する

```sh
x abox tmux :claude
```

デフォルトのコンテナを停止する

```sh
x abox stop
```

デフォルトのコンテナを一時停止する

```sh
x abox pause
```

デフォルトのコンテナを再開する

```sh
x abox resume
```

デフォルトのコンテナ内で対話式の bash を起動する

```sh
x abox cmdi bash
```

すべての abox コンテナとイメージを片付ける

```sh
x abox clearall
```

abox イメージが存在することを確認する（なければ自動再構築）

```sh
x abox prepare
```

abox イメージを強制的に再構築する（キャッシュなし）

```sh
x abox rebuild
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x abox start](/ja/mod/abox/start.md) | 新しい abox コンテナを起動する |
| [x abox stop](/ja/mod/abox/stop.md) | 指定した abox コンテナを停止する |
| [x abox restart](/ja/mod/abox/restart.md) | 指定した abox コンテナを再起動する |
| [x abox pause](/ja/mod/abox/pause.md) | 指定した abox コンテナを一時停止する |
| [x abox resume](/ja/mod/abox/resume.md) | 指定した abox コンテナを再開する |
| [x abox rm](/ja/mod/abox/rm.md) | 指定した abox コンテナを削除する |
| [x abox ls](/ja/mod/abox/ls.md) | すべての abox コンテナを一覧表示する |
| [x abox fz](/ja/mod/abox/fz.md) | FZF を使って abox コンテナを対話的に選択する |
| [x abox tmux](/ja/mod/abox/tmux.md) | tmux 経由でコンテナに接続する |
| [x abox cmd](/ja/mod/abox/cmd.md) | コンテナ内でコマンドを実行する（非対話式） |
| [x abox cmdi](/ja/mod/abox/cmdi.md) | コンテナ内でコマンドを実行する（対話式） |
| [x abox login](/ja/mod/abox/login.md) | コンテナにログインする（bash を起動） |
| [x abox clearall](/ja/mod/abox/clearall.md) | すべての abox コンテナとイメージを停止・削除する |
| [x abox prepare](/ja/mod/abox/prepare.md) | abox イメージが存在することを確認し、なければ再構築する |
| [x abox rebuild](/ja/mod/abox/rebuild.md) | キャッシュをスキップして ubuntu ベースから abox イメージを再構築する |
