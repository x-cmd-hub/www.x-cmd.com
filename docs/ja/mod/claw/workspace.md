---
url: /ja/mod/claw/workspace.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> workspace

ワークスペースのテンプレートを手動で確認・更新する


::: tip ワークスペースの AGENTS.md が古く、RUNONCE.md に対応していない場合に使用します。
移行後は、以降のテンプレート更新は RUNONCE.md を通じて自動的に処理されます。
:::


## 使用例

例: すべてのワークスペースでテンプレートが古いか確認する

```sh
x claw workspace check
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claw workspace check](#x-claw-workspace-check) | いずれかのワークスペースの AGENTS.md がテンプレートより古い場合に manager に通知する |


### x claw workspace check

いずれかのワークスペースの AGENTS.md がテンプレートより古い場合に manager に通知する


- **使用例**:

例: ワークスペースのテンプレート更新を確認する

```sh
x claw workspace check
```

- **使用方法**:

```sh
x claw workspace check
```