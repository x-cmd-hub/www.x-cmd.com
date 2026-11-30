---
url: /ja/mod/env/var.md
---
# x env var

環境をバックアップまたは復元する

## 使用例

バックアップから HELLO 環境変数を復元

```sh
x env var recover HELLO
```

すべての変数が記録した環境を復元

```sh
x env var recoverall
```

現在の node と java の PATH を np と jp という変数に記録する; node の環境をバックアップ

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

np と jp 変数に記録された環境を復元

```sh
x env var recover np jp
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | 環境変数をバックアップ |
| [x env var get_backup](#x-env-var-get-backup) | 已备份环境变量的值查看 |


### x env var backup

環境変数をバックアップ


- **使用方法**:

```sh
x env var backup
```

### x env var get_backup

已备份环境变量的值查看


- **使用方法**:

```sh
x env var get_backup
```