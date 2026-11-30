---
url: /ja/mod/ccmd/which.md
---
# x ccmd which

指定コマンドのキャッシュファイルパスを表示

## 使用例

例: curl コマンドのキャッシュパスを表示

```sh
x ccmd which curl
```

例: 引数付きコマンドのキャッシュパスを表示

```sh
x ccmd which "curl https://api.example.com"
```

## 使用方法

```sh
x ccmd which <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | キャッシュパスを問い合わせるコマンドとその引数 |
