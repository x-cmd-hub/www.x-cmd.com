---
url: /ja/mod/bakman.md
---
# x bakman

シンプルなファイルのバックアップ・復元ツール。



機能:
- タイムスタンプ付きのバックアップを自動作成
- バックアップの一覧表示・復元・整理に対応
- バックアップは元のパス構造のまま保存されます


::: tip バックアップの保存先: $___X_CMD_ROOT_DATA/bakman/
タイムスタンプ形式: YYMMDD_HHMMSS
:::


## 使用例

例: 単一ファイルをバックアップ

```sh
x bakman backup /path/to/config.json
```

例: 複数の設定ファイルをまとめてバックアップ

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

例: すべてのバックアップを一覧表示

```sh
x bakman list
```

例: ファイルのすべてのバックアップバージョンを一覧表示

```sh
x bakman list /path/to/config.json
```

例: 最新バージョンに復元

```sh
x bakman restore /path/to/config.json
```

例: 指定バージョンに復元

```sh
x bakman restore /path/to/config.json 260319_075050
```

例: 最新バックアップのフルパスを表示

```sh
x bakman latest /path/to/config.json
```

例: 古いバックアップを削除し、最新 5 件を保持（デフォルト）

```sh
x bakman clean /path/to/config.json
```

例: 個数を指定し、最新 10 件を保持

```sh
x bakman clean /path/to/config.json 10
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bakman backup](/ja/mod/bakman/backup.md) | ファイルにタイムスタンプ付きバックアップを作成 |
| [x bakman restore](/ja/mod/bakman/restore.md) | バックアップからファイルを復元 |
| [x bakman list](/ja/mod/bakman/list.md) | バックアップファイルを一覧表示 |
| [x bakman clean](/ja/mod/bakman/clean.md) | 古いバックアップを削除し、最新 N 件を保持 |
| [x bakman latest](/ja/mod/bakman/latest.md) | ファイルの最新バックアップパスを表示 |
