---
url: /ja/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

最近更新されたデータセットと提供元を一覧表示

## 使用例

例: 最近の更新を一覧表示

```sh
x dbnomics lastupdate
```

例: データセットを 50 件に制限

```sh
x dbnomics lastupdate --datasets-limit 50
```

## 使用方法

```sh
x dbnomics lastupdate [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--datasets-limit` | 返すデータセット数 (最大 100) |
| `--datasets-offset` | スキップするデータセット数 |
| `--providers-limit` | 返す提供元数 (最大 100) |
| `--providers-offset` | スキップする提供元数 |
