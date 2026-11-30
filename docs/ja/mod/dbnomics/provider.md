---
url: /ja/mod/dbnomics/provider.md
---
# x dbnomics provider

データ提供元を照会する

## 使用例

例: すべてのデータ提供元を一覧表示

```sh
x dbnomics provider
```

例: 20件の提供元までに制限

```sh
x dbnomics provider --limit 20
```

例: ECB 提供元の詳細を取得

```sh
x dbnomics provider ECB
```

## 使用方法

```sh
x dbnomics provider [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--limit` | 返される項目数 |
| `--offset` | スキップする項目数 |
