---
url: /ja/mod/repo/init.md
---
# x repo init

bare リポジトリを uninitialized から initialized に進めます。bare が無い場合は先に作成します（リモートが取得できれば clone、できなければローカルに作成）。最小の README を生成し、コミットして main へ push してから、デフォルトの worktree をアタッチします

## 使用方法

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-h` | init のヘルプを表示 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | リポジトリ id（例: x-bash/repo）。bare が無い場合は必要に応じて作成されます |


### x repo init id

リポジトリ id（例: x-bash/repo）。bare が無い場合は必要に応じて作成されます


- **使用方法**:

```sh
x repo init id
```