---
url: /ja/mod/advise.md
---
# x advise

advise jso を通じて、現在のコマンドの候補（補完、ヘルプ ...）を提供する


::: tip
対話型シェル（zsh &gt; 5.0 または bash）では、Tab キーで補完情報を取得できます
:::

::: tip `___X_CMD_ADVISE_DISABLE` 変数を 1 にすると、advise のコマンド補完機能が無効になります。
`___X_CMD_ADVISE_WITHOUT_DESC` 変数を 1 にすると、自動補完時に説明情報を表示しないことを制御できます

`___X_CMD_LANG` 変数は自動補完で表示する言語（zh または en）を制御します
:::

::: tip
`___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` 変数が 1 に設定されている場合、NON-POSIX SHELL 環境（elv、fish、nu、onsh、tcsh）で x-cmd をセットアップすると advise の注入が有効になります。
:::


## 使用例

例: advise 仕様 Viewing (AI クイックスタート)

```sh
x advise spec
```

例: 読み込まれた advise jso ファイルの一覧を表示する

```sh
x advise ls
```

例: tldr の advise jso 内容を表示する

```sh
x advise cat tldr
```

例: コマンドの補完設定を読み込む

```sh
x advise init tldr tldr/advise.jso
```

例: すべての補完パッケージを更新する

```sh
x advise man update all
```

例: 外部補完ツールとして Carapace を使用する

```sh
x advise addon use carapace
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x advise ls](/ja/mod/advise/ls.md) | 利用可能なすべての advise jso ファイルを一覧表示する |
| [x advise rm](/ja/mod/advise/rm.md) | 指定した読み込み済みの advise jso ファイルを削除します。空の場合はデフォルトですべて削除します |
| [x advise which](/ja/mod/advise/which.md) | 読み込まれた advise jso ファイルのパスを返す |
| [x advise cat](/ja/mod/advise/cat.md) | 指定した advise jso ファイルを表示する。 |
| [x advise init](/ja/mod/advise/init.md) | advise jso ファイルを使ってコマンド補完を読み込む |
| [x advise addon](/ja/mod/advise/addon.md) | コマンド補完に外部ツールを使用するかどうかを選択します |
| [x advise spec](/ja/mod/advise/spec.md) | advise 仕様ドキュメントを表示する |
| [x advise man](/ja/mod/advise/man.md) | x-cmd/advise と bash/zsh-completion の advise jso ファイルを管理する |
| [x advise autoload](/ja/mod/advise/autoload.md) | x-cmd のコマンド補完の自動ロードモードを管理する |
