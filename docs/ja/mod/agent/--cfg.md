---
url: /ja/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

永続設定（ファイルに書き込まれ、shell セッション間で有効）


::: info 主要な設定項目:
- zero_harness: デフォルトの AI ツール（内部では "harness" と呼ばれることもある）



Claude ファミリー: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

その他: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## 使用例

例: Claude をデフォルトのツールに設定する

```sh
x agent --cfg zero_harness=claude
```

例: 現在の設定を表示する

```sh
x agent --cfg cat
```

例: すべての設定をリセットする

```sh
x agent --cfg clear
```

## 使用方法

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `zero_harness=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | すべての設定を消去し、デフォルトに戻す |
| [x agent --cfg cat](#x-agent-cfg-cat) | 現在保存されている設定値を表示する |


### x agent --cfg clear

すべての設定を消去し、デフォルトに戻す


- **使用方法**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

現在保存されている設定値を表示する


- **使用方法**:

```sh
x agent --cfg cat
```