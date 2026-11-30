---
url: /ja/mod/bwh/snapshot.md
---
# x bwh snapshot

VPS のスナップショットを管理します。

## 使用例

現在の VPS で利用可能なすべてのスナップショットを一覧表示します。

```sh
x bwh snapshot list
```

指定した説明文で新しいスナップショットを作成します。

```sh
x bwh snapshot create <description>
```

指定したスナップショットを削除します。

```sh
x bwh snapshot delete <fileName>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | スナップショットを作成する。 |
| [x bwh snapshot list](#x-bwh-snapshot-list) | スナップショットのリストを取得する。 |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | ファイル名によってスナップショットを削除する。 |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | ファイル名によってスナップショットを復元する。 |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | sticky 属性を設定または解除する。 |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | sticky プロパティを設定または解除する機能を無効にする |
| [x bwh snapshot export](#x-bwh-snapshot-export) | スナップショットを別のインスタンスに転送するためのトークンを生成する。 |
| [x bwh snapshot import](#x-bwh-snapshot-import) | VEID とトークンで識別される別のインスタンスからスナップショットをインポートする。 |


### x bwh snapshot create

スナップショットを作成する。


- **使用方法**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

スナップショットのリストを取得する。


- **使用方法**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

ファイル名によってスナップショットを削除する。


- **使用方法**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

ファイル名によってスナップショットを復元する。


- **使用方法**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

sticky 属性を設定または解除する。


- **使用方法**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

sticky プロパティを設定または解除する機能を無効にする


- **使用方法**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

スナップショットを別のインスタンスに転送するためのトークンを生成する。


- **使用方法**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

VEID とトークンで識別される別のインスタンスからスナップショットをインポートする。


- **使用方法**:

```sh
x bwh snapshot import
```