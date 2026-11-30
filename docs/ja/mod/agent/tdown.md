---
url: /ja/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

setup 設定を解体 (teardown) し、x-cmd のプロンプトと skill0 のシンボリックリンクを削除する


::: info tdown は teardown の略で、setup が行った設定を取り消します：
1. ~/.agents/AGENTS.md、~/CLAUDE.md、~/.codex/AGENTS.md、~/.gemini/GEMINI.md、~/.config/opencode/AGENTS.md から x-cmd のプロンプトを削除
2. ~/.agents、~/.claude、~/.codex、~/.config/opencode、~/.openclaw 下の skills/skill0 シンボリックリンクを削除
3. 空の skills ディレクトリがあれば削除

空の markdown ファイルは保持されます。unify が生成した ~/AGENTS.md とシンボリックリンクは影響を受けません。
:::


## 使用例

例: x-cmd agent 設定を取り外す（teardown）

```sh
x agent tdown
```

## 使用方法

```sh
x agent tdown
```