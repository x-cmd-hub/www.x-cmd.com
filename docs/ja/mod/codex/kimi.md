---
url: /ja/mod/codex/kimi.md
---
# x codex kimi

codex を起動して kimi k2 モデルに接続します。


::: tip
デフォルトでは `x moonshot` モジュールを使ってモデルと API キーを設定します。`x moonshot init` を実行するとモデルを切り替えたり API キーを再設定したりできます。
:::

::: tip
Codex は v0.80.0+ から chat/completions API を非推奨とし、responses API のみをサポートします。responses API をサポートしないモデルを引き続き使うには、`x env use codex=v0.80.0` を実行してダウングレードしてください。
:::


## 使用例

kimi の API キーは対話形式で設定されます。この設定は codex モジュールで使用され、同時に moonshot や claude などのさまざまな LLM アプリケーションモジュールにも適用されます。

```sh
x moonshot --cfg
```

コマンド一つで Kimi の API キーを直接設定できます。この設定は codex モジュールで使用され、さらに moonshot や claude などの他の LLM アプリケーションモジュールにも適用されます。

```sh
x moonshot --cfg apikey="<your api key>"
```

codex を起動して kimi k2 モデルに接続します。

```sh
x codex kimi
```

## 使用方法

```sh
x codex kimi
```