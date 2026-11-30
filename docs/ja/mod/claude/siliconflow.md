---
url: /ja/mod/claude/siliconflow.md
---
# x claude siliconflow

claude-code を起動し、SiliconCloud API モデルに接続します。


::: tip
`x siliconflow --cfg apikey="<your api key>"` で API キーを設定し、claude-code が SiliconCloud API モデルにアクセスできるようにします。
:::


## 使用例

siliconflow の API キーは対話形式で設定されます。この設定は claude モジュールで使用され、同時に siliconflow や codex を含むさまざまな大規模言語モデル (LLM) アプリケーションモジュールにも適用されます。

```sh
x siliconflow init
```

コマンド一つで siliconflow の API キーを直接設定できます。この設定は claude モジュールで使用され、さらに siliconflow や codex を含む他の LLM アプリケーションモジュールにも展開されます。

```sh
x siliconflow --cfg apikey="<your api key>"
```

claude-code を起動し、SiliconCloud API モデルに接続します。

```sh
x claude sili
```

## 使用方法

```sh
x claude siliconflow|sili
```