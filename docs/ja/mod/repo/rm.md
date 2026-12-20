---
url: /ja/mod/repo/rm.md
---
# x repo rm

リポジトリを削除します：まず git worktree remove ですべての worktree を削除し、次に bare を削除します（危険 — bare がコミットの唯一のコピーを保持しています）

## 使用方法

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h` | rm のヘルプを表示 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | リポジトリ id（例: x-bash/repo） |


### x repo rm id

リポジトリ id（例: x-bash/repo）


- **使用方法**:

```sh
x repo rm id
```