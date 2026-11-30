---
url: /ja/mod/ohmyposh.md
---
# x ohmyposh

oh-my-posh は、プロンプトを描画するクロスプラットフォームツールです。

どこにいても同じ設定を使用でき、どこにいても一貫した体験を提供できます。

Getting Started の詳細なガイドについては、https://ohmyposh.dev のドキュメントを参照してください。



ohmyposh モジュールは oh-my-posh の強力な拡張機能であり、テーマのカスタマイズを簡単にします。テーマのリソースパックをダウンロードでき、異なる外観の切り替えが簡素化されます。

このモジュールにはテーマのプレビュー機能も含まれており、コマンドライン上でさまざまなテーマを直接プレビューできます。これにより、テーマの選択と変更がはるかにスムーズになります。


::: tip
このモジュールの try/untry 機能は。現在 bash と zsh の環境でのみ動作します。
:::

::: tip
ohmyposh モジュールのテーマを使用すると、現在の環境の POSH_THEME 変数が上書きされます
:::

::: tip
1_shell テーマは xonsh と互換性がありません。詳細は github.com/JanDeDobbeleer/oh-my-posh/issues/6282 を確認してください。
:::


## 使用例

コマンド `x ohmyposh fz` を実行して、oh-my-posh のテーマを対話的にプレビューします

```sh
x ohmyposh
```

montys テーマをグローバルに適用する

```sh
x ohmyposh use montys
```

カスタム設定テーマをグローバルに適用する

```sh
x ohmyposh use <custom file path>
```

現在グローバルに適用されているテーマを解除する

```sh
x ohmyposh unuse
```

現在のシェルで agnoster テーマを試す

```sh
x ohmyposh try agnoster
```

現在使用中のテーマ設定を表示する

```sh
x ohmyposh current
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ohmyposh ls](/ja/mod/ohmyposh/ls.md) | すべてのテーマを一覧表示する |
| [x ohmyposh fz](/ja/mod/ohmyposh/fz.md) | すべてのテーマのプレビューを表示する対話型リスト |
| [x ohmyposh which](/ja/mod/ohmyposh/which.md) | 指定したテーマの設定ファイルパスを取得する |
| [x ohmyposh update](/ja/mod/ohmyposh/update.md) | すべてのテーマ設定とプレビューファイルを更新する |
| [x ohmyposh use](/ja/mod/ohmyposh/use.md) | 指定したテーマをグローバルに適用する |
| [x ohmyposh unuse](/ja/mod/ohmyposh/unuse.md) | グローバルに適用されているテーマを解除する |
| [x ohmyposh try](/ja/mod/ohmyposh/try.md) | 現在のシェルで指定したテーマを試す |
| [x ohmyposh untry](/ja/mod/ohmyposh/untry.md) | 現在のシェルが試しているテーマを取り消す |
| [x ohmyposh current](/ja/mod/ohmyposh/current.md) | 現在使用中のプロンプトテーマを表示する |
| [x ohmyposh feature](/ja/mod/ohmyposh/feature.md) | 現在のテーマの feature を管理する |
| [x ohmyposh --](/ja/mod/ohmyposh/--.md) | oh-my-posh のネイティブコマンドを使用する |
