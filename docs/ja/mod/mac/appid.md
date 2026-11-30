---
url: /ja/mod/mac/appid.md
---
# x mac appid

/Applications ディレクトリ内のインストール済みアプリと App ID を一覧表示する

## 使用例

/Applications ディレクトリ内のインストール済みアプリを一覧表示する

```sh
x mac appid ls
```

Docker Desktop の App ID を調べる

```sh
x mac appid get Docker.app
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | すべてのアプリの App ID を一覧表示する |
| [x mac appid get](#x-mac-appid-get) | 指定したアプリの App ID を取得する |


### x mac appid ls

すべてのアプリの App ID を一覧表示する


- **使用方法**:

```sh
x mac appid ls
```

### x mac appid get

指定したアプリの App ID を取得する


- **使用方法**:

```sh
x mac appid get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アプリケーション名 |
