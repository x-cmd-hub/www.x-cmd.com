---
url: /ja/mod/bwh/iso.md
---
# x bwh iso

VPS の ISO イメージを管理します。

## 使用例

インストール済みイメージの情報を表示し、相关信息を提供する

```sh
x bwh iso
```

現在インストールされているイメージの情報を表示する

```sh
x bwh iso current
```

起動元の ISO イメージを ubuntu-20.04-x86_64 に設定する

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | 現在のミラー情報を表示する |
| [x bwh iso ls](#x-bwh-iso-ls) | 利用可能な OS の一覧を表示する |
| [x bwh iso unmount](#x-bwh-iso-unmount) | ISO イメージを削除し、VM をプライマリストレージから起動するように設定する |
| [x bwh iso mount](#x-bwh-iso-mount) | 起動元の ISO イメージを設定する |


### x bwh iso current

現在のミラー情報を表示する


- **使用方法**:

```sh
x bwh iso current
```

### x bwh iso ls

利用可能な OS の一覧を表示する


- **使用方法**:

```sh
x bwh iso ls
```

### x bwh iso unmount

ISO イメージを削除し、VM をプライマリストレージから起動するように設定する


- **使用方法**:

```sh
x bwh iso unmount
```

### x bwh iso mount

起動元の ISO イメージを設定する


- **使用方法**:

```sh
x bwh iso mount
```