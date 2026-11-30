---
url: /ja/mod/starship.md
---
# x starship

Starship は、あらゆるシェルで使えるミニマルで超高速、無限にカスタマイズ可能なプロンプトです！

詳細な入門ガイドについては、https://starship.rs のドキュメントを参照してください。



starship モジュールは Starship 向けの拡張モジュールで、ひとつのコマンドでテーマを簡単に切り替えられます。

このモジュールにはテーマのプレビュー機能が付いており、コマンドライン上で異なるテーマを直接プレビューできるため、テーマの選択と変更がスムーズになります。


::: tip
このモジュールの try/untry 機能は、現時点では bash と zsh の環境のみに対応しています。
:::

::: tip
starship モジュールのテーマを使用すると、現在の環境の STARSHIP_CONFIG 変数が上書きされます
:::


## 使用例

`x starship fz` コマンドを呼び出して、starship テーマを対話的にプレビューする

```sh
x starship
```

'gruvbox-rainbow' テーマをグローバルに適用する

```sh
x starship use gruvbox-rainbow
```

カスタム設定テーマをグローバルに適用する

```sh
x starship use path/to/custom.toml
```

グローバルに適用されたテーマを解除する

```sh
x starship unuse
```

現在のシェルで 'pastel-powerline' テーマを試す

```sh
x starship try pastel-powerline
```

現在使用しているテーマの設定を表示する

```sh
x starship current
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x starship ls](/ja/mod/starship/ls.md) | すべてのテーマを一覧表示する |
| [x starship fz](/ja/mod/starship/fz.md) | すべてのテーマのプレビューを表示する対話式リスト |
| [x starship which](/ja/mod/starship/which.md) | 指定したテーマの設定ファイルパスを取得する |
| [x starship update](/ja/mod/starship/update.md) | すべてのテーマ設定とプレビューファイルを更新する |
| [x starship use](/ja/mod/starship/use.md) | 指定したテーマをグローバルに適用する |
| [x starship unuse](/ja/mod/starship/unuse.md) | グローバルに適用されたテーマを解除する |
| [x starship try](/ja/mod/starship/try.md) | 現在のシェルで指定したテーマを試す |
| [x starship untry](/ja/mod/starship/untry.md) | 現在のシェルで試しているテーマを解除する |
| [x starship current](/ja/mod/starship/current.md) | 現在使用しているプロンプトテーマを表示する |
| [x starship feature](/ja/mod/starship/feature.md) | 現在のテーマの機能を管理する |
| [x starship --](/ja/mod/starship/--.md) | starship のネイティブコマンドを使用する |
