---
url: /ja/mod/bwh/backup.md
---
# x bwh backup

VPS のバックアップを管理します。

## 使用例

現在の VPS で利用可能なすべてのバックアップを一覧表示します。

```sh
x bwh backup list
```

`<backupToken>` で識別されるバックアップをスナップショットにコピーします。

```sh
x bwh backup copytosnapshot <backupToken>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | 自動バックアップの一覧を取得する。 |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Backuptoken で識別されるバックアップを、復元可能なスナップショットにコピーする。 |


### x bwh backup list

自動バックアップの一覧を取得する。


- **使用方法**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Backuptoken で識別されるバックアップを、復元可能なスナップショットにコピーする。


- **使用方法**:

```sh
x bwh backup copytosnapshot
```