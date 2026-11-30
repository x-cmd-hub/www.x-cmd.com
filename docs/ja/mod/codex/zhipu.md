---
url: /ja/mod/codex/zhipu.md
---
# x codex zhipu

codex を起動して zhipu モデルに接続します。


::: tip
デフォルトでは `x zhipu` モジュールを使ってモデルと API キーを設定します。`x zhipu init` を実行するとモデルを切り替えたり API キーを再設定したりできます。
:::

::: tip
Codex は v0.80.0+ から chat/completions API を非推奨とし、responses API のみをサポートします。responses API をサポートしないモデルを引き続き使うには、`x env use codex=v0.80.0` を実行してダウングレードしてください。
:::


## 使用例

zhipu の API キーは対話形式で設定されます。この設定は codex モジュールで使用され、同時に zhipu や claude などのさまざまな LLM アプリケーションモジュールにも適用されます。

```sh
x zhipu --cfg
```

コマンド一つで zhipu の API キーを直接設定できます。この設定は codex モジュールで使用され、さらに zhipu や claude などの他の LLM アプリケーションモジュールにも適用されます。

```sh
x zhipu --cfg apikey="<your api key>"
```

codex を起動して zhipu モデルに接続します。

```sh
x codex zhipu
```

## 使用方法

```sh
x codex zhipu|glm
```