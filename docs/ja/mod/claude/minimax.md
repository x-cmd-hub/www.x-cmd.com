---
url: /ja/mod/claude/minimax.md
---
# x claude minimax

claude-code を起動し、MiniMax モデルに接続します。


::: tip
`x minimax --cfg apikey="<your api key>"` で API キーを設定し、claude-code が MiniMax モデルにアクセスできるようにします。
:::


## 使用例

MiniMax の API キーは対話形式で設定されます。この設定は claude モジュールで使用され、同時に codex を含むさまざまな大規模言語モデル (LLM) アプリケーションモジュールにも適用されます。

```sh
x minimax init
```

コマンド一つで MiniMax の API キーを直接設定できます。この設定は claude モジュールで使用され、さらに codex を含む他の LLM アプリケーションモジュールにも展開されます。

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

claude-code を起動し、MiniMax モデルに接続します。

```sh
x claude mm
```

## 使用方法

```sh
x claude minimax|mm
```