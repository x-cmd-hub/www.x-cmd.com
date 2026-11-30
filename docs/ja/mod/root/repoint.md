---
url: /ja/mod/root/repoint.md
---
# x root repoint

x-cmd ルートディレクトリ（`___X_CMD_ROOT`）の実際の指す先を管理する — ルートインスタンスフォルダを別の場所へ移動し、元の場所にはシンボリックリンクを残す

## 使用例

x-cmd ルートディレクトリが指している実際のパスを表示する

```sh
x root repoint
```

ルートインスタンスフォルダを ~/disk2/x-cmd-root へ移動する。元の ___X_CMD_ROOT パスはそれを指すシンボリックリンクのまま残る

```sh
x root repoint apply ~/disk2/x-cmd-root
```

repoint を元に戻し、ルートインスタンスフォルダをデフォルトパスに戻す

```sh
x root repoint revoke
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | x-cmd ルートディレクトリが指している実際のパスを表示する（シンボリックリンクを解決した後の実パス） |
| [x root repoint apply](#x-root-repoint-apply) | x-cmd のルートインスタンスフォルダを対象パスへ移動し、`___X_CMD_ROOT` がシンボリックリンク経由でそれを指すようにする（対象パスは存在していない必要がある） |
| [x root repoint revoke](#x-root-repoint-revoke) | repoint を元に戻す — ルートインスタンスフォルダを `___X_CMD_ROOT` のデフォルトパスへ戻し、シンボリックリンクを削除する |


### x root repoint current

x-cmd ルートディレクトリが指している実際のパスを表示する（シンボリックリンクを解決した後の実パス）


- **使用方法**:

```sh
x root repoint current
```

### x root repoint apply

x-cmd のルートインスタンスフォルダを対象パスへ移動し、`___X_CMD_ROOT` がシンボリックリンク経由でそれを指すようにする（対象パスは存在していない必要がある）


- **使用例**:

対象フォルダのパス（存在していない必要がある。移動時に自動作成される）

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **使用方法**:

```sh
x root repoint apply <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ルートインスタンスフォルダを ~/disk2/x-cmd-root へ移動する。`___X_CMD_ROOT` はそれを指すシンボリックリンクになる |


### x root repoint revoke

repoint を元に戻す — ルートインスタンスフォルダを `___X_CMD_ROOT` のデフォルトパスへ戻し、シンボリックリンクを削除する


- **使用例**:

デフォルトパスに戻し、`___X_CMD_ROOT` を実在のフォルダに戻す

```sh
x root repoint revoke
```

- **使用方法**:

```sh
x root repoint revoke
```