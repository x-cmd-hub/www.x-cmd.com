---
url: /ja/mod/codex/minimax.md
---
# x codex minimax

codex を起動して MiniMax モデルに接続します。


::: tip
デフォルトでは `x minimax` モジュールを使ってモデルと API キーを設定します。`x minimax init` を実行するとモデルを切り替えたり API キーを再設定したりできます。
:::

::: tip
MiniMax Token Plan の Responses エンドポイント経由で接続します。MiniMax Token Plan のサブスクリプションとその API キーが必要です。
:::


## 使用例

MiniMax の API キーは対話形式で設定されます。この設定は codex モジュールで使用され、同時に MiniMax や claude などのさまざまな LLM アプリケーションモジュールにも適用されます。

```sh
x minimax init
```

コマンド一つで MiniMax の API キーを直接設定できます。この設定は codex モジュールで使用され、さらに MiniMax や claude などの他の LLM アプリケーションモジュールにも適用されます。

```sh
x minimax --cfg apikey="<your api key>"
```

codex を起動して MiniMax モデルに接続します。

```sh
x codex minimax
```

## 使用方法

```sh
x codex minimax|mm
```