---
url: /ja/mod/dns/backup.md
---
# x dns backup

現在の DNS 状態を名前付きバックアップに保存する


::: tip バックアップファイルは `$___X_CMD_ROOT_DATA/dns/backup/<name>.json` に保存されます。
`x dns restore` と併用すると、DNS を変更する前に現在の状態を保存できます。
:::


## 使用方法

```sh
x dns backup
```