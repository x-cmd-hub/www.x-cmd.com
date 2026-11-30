---
url: /ja/mod/grep.md
---
# x grep

grep は、特定のパターンに一致する行をファイルや標準入力から検索するための

強力なテキスト検索ツールです。このモジュールは fzf を活用して grep に

対話型アプリを提供し、コマンドの結果をリアルタイムで確認できるようにします。

## 使用例

例: 対話型アプリを起動してカレントディレクトリを検索する

```sh
x grep
```

例: fzf の対話型検索を使う

```sh
x grep --fz
```

例: パイプからデータを受け取って対話的に検索する

```sh
x ascii | x grep
```

例: 指定したディレクトリを検索する

```sh
x grep --fzfapp ~/.x-cmd.root
```

例: grep コマンドを直接実行する

```sh
x grep --cmd "pattern" file.txt
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x grep --fz](/ja/mod/grep/--fz.md) | fzf を活用して grep に対話型アプリを提供する |
| [x grep --cmd](/ja/mod/grep/--cmd.md) | grep コマンドを直接実行する |
