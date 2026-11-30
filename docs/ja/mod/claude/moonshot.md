---
url: /ja/mod/claude/moonshot.md
---
# x claude moonshot

claude-code を起動して Moonshot AI モデルに接続します。


::: tip
`x moonshot --cfg apikey="<your api key>"` を使って API キーを設定し、claude-code が Moonshot AI モデルに正しくアクセスできるようにする
:::


## 使用例

Moonshot の api key は対話形式で設定されます。この設定は claude モジュールで使用され、moonshot や codex を含むさまざまな Large Language Model (LLM) アプリケーションモジュールにも同時に適用されます。

```sh
x moonshot init
```

Moonshot の API キーは、コマンド一つで直接設定できます。この設定は claude モジュールで使用され、さらに moonshot や codex を含む他の LLM アプリケーションモジュールにも展開されます。

```sh
x moonshot --cfg apikey="<your api key>"
```

claude-code を起動して Moonshot AI モデルに接続します。

```sh
x claude moonshot
```

## 使用方法

```sh
x claude moonshot
```