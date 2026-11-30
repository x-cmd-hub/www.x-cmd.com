---
url: /ja/mod/emoji.md
---
# x emoji

絵文字を一覧表示

## 使用例

例: 対話型アプリですべての絵文字を表示する

```sh
x emoji
```

例: すべての絵文字を一覧表示する

```sh
x emoji ls
```

例: smileys/face-smiling グループの絵文字を一覧表示する

```sh
x emoji ls smileys face-smiling
```

例: smileys グループの絵文字を CSV 形式で一覧表示する

```sh
x emoji ls smileys --csv
```

例: 絵文字を表形式で一覧表示する

```sh
x emoji ls --table
```

例: すべての絵文字グループを一覧表示する

```sh
x emoji ls --group
```

例: ローカルの絵文字リソースパッケージを更新する

```sh
x emoji update
```

例: 絵文字リソースのキャッシュパスを表示する

```sh
x emoji which
```
## はじめに



emoji モジュールは、emoji の表現を表示します。


1. TUI アプリとして emoji を表示する:
    - ユーザーは端末で emoji のキーワードを対話的に検索して、該当する emoji を見つけられます。
    - あるいは、カテゴリ内でショートカットキー `f` を使って emoji の種類で絞り込めます。
2. カテゴリごとに emoji を表示する: `--group` パラメータを使うと、すべての emoji をグループごとに確認できます。



## theme feature との組み合わせ



theme の emoji 機能を使うと、theme のプロンプトに面白い emoji を添えられます。たとえば:


```bash
# たとえば、サッカーを追加します
x theme feature use emoji "⚽️ "
```



詳しくは [theme の emoji 紹介](/ja/theme/emoji.md) をご覧ください。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x emoji ls](/ja/mod/emoji/ls.md) | 絵文字を表示する |
| [x emoji update](/ja/mod/emoji/update.md) | ローカルの絵文字リソースパッケージを更新する |
| [x emoji which](/ja/mod/emoji/which.md) | 絵文字リソースパックのキャッシュパスを確認する |
