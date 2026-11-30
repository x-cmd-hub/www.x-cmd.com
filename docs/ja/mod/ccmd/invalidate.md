---
url: /ja/mod/ccmd/invalidate.md
---
# x ccmd invalidate

指定コマンドのキャッシュを無効化し、次回実行時に再生成されます

## 使用例

例: curl コマンドのキャッシュを削除

```sh
x ccmd invalidate curl
```

例: 引数付き 특정コマンドのキャッシュを削除

```sh
x ccmd invalidate "curl https://api.example.com"
```

## 使用方法

```sh
x ccmd invalidate|- <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | キャッシュを無効化するコマンドとその引数 |
