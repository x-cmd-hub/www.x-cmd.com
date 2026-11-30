---
url: /ja/mod/claude/mthreads.md
---
# x claude mthreads

claude-code を起動して MOORE THREADS モデルに接続する。


::: tip
`x mthreads --cfg apikey="<your api key>"` で API キーを設定すると、claude-code が MOORE THREADS モデルに正しくアクセスできるようになります。
:::


## 使用例

MOORE THREADS の API キーは対話形式で設定されます。この設定は claude モジュールで使用され、同時に codex を含むさまざまな Large Language Model (LLM) アプリケーションモジュールにも適用されます。

```sh
x mthreads init
```

MOORE THREADS の API キーを 1 つのコマンドで直接設定できる。この設定は claude モジュールで使用され、codex を含むその他の LLM アプリケーションモジュールにも展開される

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

claude-code を起動して MOORE THREADS モデルに接続する。

```sh
x claude mt
```

## 使用方法

```sh
x claude mthreads|mt
```