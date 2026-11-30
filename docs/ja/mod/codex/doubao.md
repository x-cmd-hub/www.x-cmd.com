---
url: /ja/mod/codex/doubao.md
---
# x codex doubao

codex を起動して doubao モデルに接続します。


::: tip
デフォルトでは `x doubao` モジュールを使ってモデルと Coding Plan API キーを設定します。`x doubao init` を実行するとモデルを切り替えたり API キーを再設定したりできます。
:::

::: tip
別の方法として `export DOUBAO_API_KEY="<your api key>"` を使用して Doubao Coding Plan の API キーを設定し、codex が doubao モデルにアクセスできるようにします。
:::


## 使用例

doubao の Coding Plan API キーは対話形式で設定されます。この設定は codex モジュールで使用され、同時に doubao や claude などのさまざまな LLM アプリケーションモジュールにも適用されます。

```sh
x doubao init
```

コマンド一つで doubao の Coding Plan API キーを直接設定できます。この設定は codex モジュールで使用され、さらに doubao や claude などの他の LLM アプリケーションモジュールにも適用されます。

```sh
x doubao --cfg codingapikey="<your api key>"
```

codex を起動して doubao モデルに接続します。

```sh
x codex doubao
```

## 使用方法

```sh
x codex doubao
```