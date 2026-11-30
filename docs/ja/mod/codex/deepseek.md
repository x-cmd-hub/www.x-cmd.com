---
url: /ja/mod/codex/deepseek.md
---
# x codex deepseek

codex を起動して DeepSeek モデルに接続します。


::: tip
デフォルトでは `x deepseek` モジュールを使ってモデルと API キーを設定します。`x deepseek init` を実行するとモデルを切り替えたり API キーを再設定したりできます。
:::

::: tip
Codex は v0.80.0+ から chat/completions API を非推奨とし、responses API のみをサポートします。responses API をサポートしないモデルを引き続き使うには、`x env use codex=v0.80.0` を実行してダウングレードしてください。
:::


## 使用例

deepseek の API キーは対話形式で設定されます。この設定は codex モジュールで使用され、同時に deepseek や claude などのさまざまな LLM アプリケーションモジュールにも適用されます。

```sh
x deepseek init
```

コマンド一つで DeepSeek の API キーを直接設定できます。この設定は codex モジュールで使用され、さらに DeepSeek や claude などの他の LLM アプリケーションモジュールにも適用されます。

```sh
x deepseek --cfg apikey="<your api key>"
```

codex を起動して DeepSeek モデルに接続します。

```sh
x codex ds
```

## 使用方法

```sh
x codex deepseek|ds
```