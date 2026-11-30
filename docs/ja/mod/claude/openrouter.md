---
url: /ja/mod/claude/openrouter.md
---
# x claude openrouter

claude-code を起動し、OpenRouter 経由で AI モデルを利用する


::: tip
`x openrouter --cfg apikey="<your api key>"` で API キーを設定し、claude-code が OpenRouter 経由で AI モデルを利用できるようにします
:::


## 使用例

OpenRouter の API キーを対話的に設定する。この設定は claude モジュールで使用され、openrouter や codex などの他の LLM 関連モジュールと共有される

```sh
x openrouter init
```

1つのコマンドで OpenRouter の api key を設定します。この設定は claude モジュールで使用され、openrouter や codex などの他の LLM 関連モジュールと共有されます

```sh
x openrouter --cfg apikey="<your api key>"
```

OpenRouter 経由で AI モデルを使用する claude-code を起動する

```sh
x claude or
```

## 使用方法

```sh
x claude openrouter|or
```