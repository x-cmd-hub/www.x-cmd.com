---
url: /ja/mod/neo.md
---
# x neo

Neofetch は screenfetch の更新版であり、"neo" は "new" を意味します。

X-CMD はこれを『マトリックス』の Neo と解釈しています。デフォルトの

サブコマンド "fetch" は neofetch に似た機能を提供します。



将来的には、neo はシステム情報に基づいてユーザーの OS の管理と

理解を支援する AI エージェントへと進化していく予定です。

まもなく "x neo chat" を提供し、対話式の OS 支援を実現します。



現在、これはオペレーティングシステム、カーネル、稼働時間、パッケージ、シェル、

デスクトップ環境、ウィンドウマネージャー、CPU、GPU、メモリなどのシステム情報と

ディストリビューションの ASCII アートロゴを一緒に表示します。

標準および大型の ASCII アートロゴ、複数の表示モード（mini/std/all/llm/ui）、

カスタマイズ可能な情報ウィジェットに対応しています。


::: tip 'x neo logo ls' でサポートされているすべてのディストリビューションのロゴを確認できます
'x neo logo large &lt;name&gt;' で大型の ASCII アートを表示します

'x neo --cfg' で起動時の動作を設定します
:::


## 使用例

デフォルト設定でシステム情報を表示する

```sh
x neo
```

利用可能なすべてのシステム情報を表示する

```sh
x neo fetch --all
```

サポートされているすべてのディストリビューションのロゴを一覧表示する

```sh
x neo logo ls
```

Arch Linux の ASCII アートロゴを出力する

```sh
x neo logo print arch
```

大きな Arch Linux ロゴを出力する

```sh
x neo logo large arch
```

最小限のシステム情報を表示する

```sh
x neo fetch --mini
```

ロゴなしでシステム情報を表示する

```sh
x neo fetch --no-logo
```

起動時の動作を設定する

```sh
x neo --cfg
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x neo fetch](/ja/mod/neo/fetch.md) | システム情報を表示する (デフォルトコマンド) |
| [x neo logo](/ja/mod/neo/logo.md) | ロゴ操作 - ASCII アートのロゴを出力する |
| [x neo update](/ja/mod/neo/update.md) | neo モジュールを更新する |
| [x neo boot](/ja/mod/neo/boot.md) | 起動時の表示ためのブート操作 |
| [x neo fastfetch](/ja/mod/neo/fastfetch.md) | fastfetch コマンドを実行する |
| [x neo --cfg](/ja/mod/neo/--cfg.md) | neo の設定を行う (起動、tmux、ssh モード) |
