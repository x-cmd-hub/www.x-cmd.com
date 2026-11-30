---
url: /ja/mod/claude/statusline.md
---
# x claude statusline

Claude Code のステータスラインコンポーネントを管理する（`x theme statusline` と同等）

## 使用例

el テーマで Claude Code のステータスラインを設定する (デフォルト)

```sh
x claude stl setup
```

"ice" テーマで Claude Code のステータスラインを設定する

```sh
x claude stl setup --theme ice
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claude statusline setup](#x-claude-statusline-setup) | 指定した theme で Claude Code のステータスラインを設定する |


### x claude statusline setup

指定した theme で Claude Code のステータスラインを設定する


- **使用方法**:

```sh
x claude statusline|stl setup [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--theme` |  | ステータスラインのテーマを指定する |
