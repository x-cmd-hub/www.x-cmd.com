---
url: /ja/mod/claude/kimi.md
---
# x claude kimi

claude-code を起動し、kimi のコードモデルに接続します。


::: tip
`x kimi --cfg apikey="<your api key>"` で API キーを設定し、claude-code が kimi コードモデルにアクセスできるようにします。
:::


## 使用例

kimi の API キーは対話形式で設定されます。この設定は claude モジュールで使用され、同時に moonshot や codex を含むさまざまな大規模言語モデル (LLM) アプリケーションモジュールにも適用されます。

```sh
x kimi init
```

コマンド一つで Kimi の API キーを直接設定できます。この設定は claude モジュールで使用され、さらに moonshot や codex を含む他の LLM アプリケーションモジュールにも展開されます。

```sh
x kimi --cfg apikey="<your api key>"
```

claude-code を起動し、kimi のコードモデルに接続します。

```sh
x claude kimi
```

## 使用方法

```sh
x claude kimi
```