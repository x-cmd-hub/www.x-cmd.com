---
url: /ja/mod/bakman/restore.md
---
# x bakman restore

バックアップからファイルを復元

## 使用例

例: 最新バージョンを復元

```sh
x bakman restore /path/to/config.json
```

例: 指定バージョンを復元

```sh
x bakman restore /path/to/config.json 260319_075050
```

## 使用方法

```sh
x bakman restore <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 復元するファイルパス |
| `#2` | バックアップバージョンのタイムスタンプ（省略時は最新） |
