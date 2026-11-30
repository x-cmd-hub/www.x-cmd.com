---
url: /ja/mod/claude/zhipu.md
---
# x claude zhipu

claude-code を起動して zhipu モデルに接続する。


::: tip
`x zhipu --cfg apikey="<your api key>"` で API キーを設定すると、claude-code が zhipu モデルに正しくアクセスできるようになります。
:::


## 使用例

zhipu の API キーは対話形式で設定されます。この設定は claude モジュールで使用され、同時に zhipu や codex を含むさまざまな Large Language Model (LLM) アプリケーションモジュールにも適用されます。

```sh
x zhipu init
```

zhipu の API キーを 1 つのコマンドで直接設定できる。この設定は claude モジュールで使用され、zhipu や codex を含むその他の LLM アプリケーションモジュールにも展開される

```sh
x zhipu --cfg apikey="<your api key>"
```

claude-code を起動して zhipu モデルに接続する。

```sh
x claude zhipu
```

## 使用方法

```sh
x claude zhipu
```