---
url: /ja/mod/claude/deepseek.md
---
# x claude deepseek

claude-code を起動して DeepSeek モデルに接続する。


::: tip
`x deepseek --cfg apikey="<your api key>"` で API キーを設定すると、claude-code が DeepSeek モデルに正しくアクセスできるようになります。
:::


## 使用例

deepseek の API キーは対話形式で設定されます。この設定は claude モジュールで使用され、同時に deepseek や codex を含むさまざまな Large Language Model (LLM) アプリケーションモジュールにも適用されます。

```sh
x deepseek init
```

DeepSeek の API キーを 1 つのコマンドで直接設定できる。この設定は claude モジュールで使用され、deepseek や codex を含むその他の LLM アプリケーションモジュールにも展開される

```sh
x deepseek --cfg apikey="<your api key>"
```

claude-code を起動して DeepSeek モデルに接続する。

```sh
x claude ds
```

## 使用方法

```sh
x claude deepseek|ds
```