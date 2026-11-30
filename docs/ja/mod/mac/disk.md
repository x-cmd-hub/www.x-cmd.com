---
url: /ja/mod/mac/disk.md
---
# x mac disk

ディスク管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | ディスクの一覧を表示します |
| [x mac disk info](#x-mac-disk-info) | ディスク情報を確認します |
| [x mac disk eject](#x-mac-disk-eject) | 取り出し可能なすべてのディスクを取り出します |
| [x mac disk fs](#x-mac-disk-fs) | MacOS OS がサポートするファイルシステムの種類を一覧表示します |


### x mac disk list

ディスクの一覧を表示します


- **使用方法**:

```sh
x mac disk list|ls
```

### x mac disk info

ディスク情報を確認します


- **使用方法**:

```sh
x mac disk info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ディスク識別子。例: /dev/disk0 |


### x mac disk eject

取り出し可能なすべてのディスクを取り出します


- **使用方法**:

```sh
x mac disk eject
```

### x mac disk fs

MacOS OS がサポートするファイルシステムの種類を一覧表示します


- **使用方法**:

```sh
x mac disk fs
```