---
url: /ja/mod/webtop/home.md
---
# x webtop home

webtop コンテナの HOME ディレクトリマッピングの管理

## 使用例

webtop コンテナの HOME ディレクトリのマッピングパスを表示する

```sh
x webtop home get
```

x-webtop-40000 コンテナにマッピングされた HOME ディレクトリに移動する

```sh
x webtop home cd x-webtop-40000
```

x-webtop-40000 コンテナの HOME ディレクトリマッピングを削除する

```sh
x webtop home rm x-webtop-40000
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | webtop コンテナの HOME ディレクトリのマッピングパスを表示する |
| [x webtop home cd](#x-webtop-home-cd) | webtop コンテナにマッピングされた HOME ディレクトリに移動する |
| [x webtop home ls](#x-webtop-home-ls) | webtop コンテナにマッピングされた HOME ディレクトリを確認する（対話型アプリはデフォルトで有効） |
| [x webtop home rm](#x-webtop-home-rm) | webtop コンテナから HOME ディレクトリマッピングを削除する |


### x webtop home get

webtop コンテナの HOME ディレクトリのマッピングパスを表示する


- **使用方法**:

```sh
x webtop home get
```

### x webtop home cd

webtop コンテナにマッピングされた HOME ディレクトリに移動する


- **使用方法**:

```sh
x webtop home cd <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop コンテナ |


### x webtop home ls

webtop コンテナにマッピングされた HOME ディレクトリを確認する（対話型アプリはデフォルトで有効）


- **使用方法**:

```sh
x webtop home ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--app` | 対話型アプリを有効にする |
| `--raw` | 元のデータを表示する |


### x webtop home rm

webtop コンテナから HOME ディレクトリマッピングを削除する


- **使用方法**:

```sh
x webtop home rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop コンテナ |
