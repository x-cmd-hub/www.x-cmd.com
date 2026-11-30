---
url: /ja/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - ターミナルがもっと気持ちよくなる

## コマンドラインのプロンプトに絵文字を追加する

`x theme` モジュールでは、コマンドラインのプロンプトにさまざまな `emojis` を追加でき、ターミナルがもっと自分らしく楽しくなります。

たとえば、現在のセッションのプロンプトに親指を立てる絵文字 (👍) を追加したり、Zhongshan の今日の天気を表示したりできます:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/ja/image/mod/theme.2_1.webp)

特定の `emojis` をグローバルな環境のプロンプトに追加したいときは、次のようなコマンドを使います:

```sh
x theme feature use emoji 👍
```

## プロンプトの記号を調整する

`x theme` モジュールには、コマンドラインのプロンプトの記号を変更する機能があります。特定の文化や記号に興味があり、プロンプトに文化固有の記号を表示したい場合は、次のコマンドを試してみてください。

たとえば、現在のセッションのプロンプトの記号を道教の文字やエジプトの文字に変えてみてください:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/ja/image/mod/theme.2_2.webp)

## transient 機能を使う

ターミナルを使うときに現在の操作へ意識を集中し、余計な情報に気を取られないようにするため、`x theme` モジュールは強力な機能 `transient` も提供しています。

transient 機能を有効にすると、コマンドを実行するたびに古いプロンプトの内容が自動的に消去され、関係ない情報の表示が減ります。

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/ja/image/mod/theme.2_3.webp)

---
[詳細] theme モジュールについてもっと知りたい場合は、x-cmd 公式サイト - x-cmd.com/mod/theme を訪れてください
