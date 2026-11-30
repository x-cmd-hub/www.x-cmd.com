---
url: /ja/mod/gl/snippet.md
---
# x gl snippet

スニペット管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | すべてのスニペットを一覧表示 |
| [x gl snippet add](#x-gl-snippet-add) | 新しいスニペットを作成 |
| [x gl snippet get](#x-gl-snippet-get) | 単一のスニペットを取得 |
| [x gl snippet file](#x-gl-snippet-file) | ファイルの中身をプレーンテキストとして返します |
| [x gl snippet edit](#x-gl-snippet-edit) | 既存のスニペットを更新 |
| [x gl snippet rm](#x-gl-snippet-rm) | 既存のスニペットを削除 |
| [x gl snippet public](#x-gl-snippet-public) | すべての公開スニペットを一覧表示 |


### x gl snippet list

すべてのスニペットを一覧表示


- **使用方法**:

```sh
x gl snippet list|ls
```

### x gl snippet add

新しいスニペットを作成


- **使用方法**:

```sh
x gl snippet add
```

### x gl snippet get

単一のスニペットを取得


- **使用方法**:

```sh
x gl snippet get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 取得するスニペットの ID |


### x gl snippet file

ファイルの中身をプレーンテキストとして返します


- **使用方法**:

```sh
x gl snippet file|f <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 取得するスニペットの ID |


### x gl snippet edit

既存のスニペットを更新


- **使用方法**:

```sh
x gl snippet edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 更新するスニペットの ID |


### x gl snippet rm

既存のスニペットを削除


- **使用方法**:

```sh
x gl snippet rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 削除するスニペットの ID |


### x gl snippet public

すべての公開スニペットを一覧表示


- **使用方法**:

```sh
x gl snippet public|p
```