---
url: /ja/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

一時設定（現在の shell セッションのみ有効、ファイルに書き込まない）


::: info `--cur` は現在の端末セッションの AI ツールを一時的に切り替えます。
保存済みのデフォルトを変更せずに --cfg を上書きします。

例: `x agent --cur set zero_harness=codex` を実行し、続けて `x agent request "test"` — デフォルトを変更せずに codex を使用
:::


## 使用例

例: kimi-cli に一時的に切り替え（現在の端末のみ）

```sh
x agent --cur set zero_harness=kimi-cli
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | 一時的な設定値を設定する |


### x agent --cur set

一時的な設定値を設定する


- **使用方法**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | 一時的な既定の AI ツール |


### x agent --cur set zero_harness=

一時的な既定の AI ツール


- **使用方法**:

```sh
x agent --cur set zero_harness=
```