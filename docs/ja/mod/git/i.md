---
url: /ja/mod/git/i.md
---
# x git i

現在のリポジトリの issue 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x git i ls](#x-git-i-ls) | 現在のリポジトリのイシューを一覧表示する |
| [x git i create](#x-git-i-create) | 現在のリポジトリに新しいイシューを追加する |
| [x git i reopen](#x-git-i-reopen) | 現在のリポジトリでクローズ済みのイシューを再度開く |
| [x git i edit](#x-git-i-edit) | 現在のリポジトリのイシューを編集する |
| [x git i close](#x-git-i-close) | 現在のリポジトリのイシューをクローズする |
| [x git i open](#x-git-i-open) | 現在のリポジトリのイシュー管理ページをウェブブラウザで開く |


### x git i ls

現在のリポジトリのイシューを一覧表示する


- **使用方法**:

```sh
x git i|issue ls
```

### x git i create

現在のリポジトリに新しいイシューを追加する


- **使用方法**:

```sh
x git i|issue create
```

### x git i reopen

現在のリポジトリでクローズ済みのイシューを再度開く


- **使用方法**:

```sh
x git i|issue reopen <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシューを識別する番号 |


### x git i edit

現在のリポジトリのイシューを編集する


- **使用方法**:

```sh
x git i|issue edit
```

### x git i close

現在のリポジトリのイシューをクローズする


- **使用方法**:

```sh
x git i|issue close
```

### x git i open

現在のリポジトリのイシュー管理ページをウェブブラウザで開く


- **使用方法**:

```sh
x git i|issue open
```