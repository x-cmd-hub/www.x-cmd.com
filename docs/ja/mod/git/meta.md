---
url: /ja/mod/git/meta.md
---
# x git meta

git メタ情報の取得ツール

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x git meta info](#x-git-meta-info) | 現在の git リポジトリのメタ情報を出力 |
| [x git meta size](#x-git-meta-size) | 現在の git メタデータサイズを出力 |
| [x git meta id](#x-git-meta-id) | オブジェクトのハッシュ ID を出力 |
| [x git meta branch](#x-git-meta-branch) | 現在のブランチ名を出力 |
| [x git meta tag](#x-git-meta-tag) | 現在の HEAD に対応する git タグ名を出力 |
| [x git meta name](#x-git-meta-name) | メタ設定名を出力 |
| [x git meta owner](#x-git-meta-owner) | 設定の origin オーナーを出力 |
| [x git meta path](#x-git-meta-path) | 設定の origin リポジトリパスを出力 |
| [x git meta url](#x-git-meta-url) | 設定の origin URL を出力 |
| [x git meta root](#x-git-meta-root) | メタデータのルートパスを出力 |
| [x git meta config](#x-git-meta-config) | 設定内容を表示 |
| [x git meta sizetop](#x-git-meta-sizetop) | git メタデータサイズを出力 |
| [x git meta lastfetch](#x-git-meta-lastfetch) | 直近の fetch 時刻を出力 |
| [x git meta lastmodified](#x-git-meta-lastmodified) | 最終更新時刻を出力 |
| [x git meta sincelastfetch](#x-git-meta-sincelastfetch) | 現在時刻と直近の fetch 時刻との差を出力 |
| [x git meta sincelastmodified](#x-git-meta-sincelastmodified) | 現在時刻と最終更新時刻との差を出力 |
| [x git meta isclean](#x-git-meta-isclean) | リポジトリがクリーンかどうかを返します |
| [x git meta commit](#x-git-meta-commit) | すべてのコミットを出力 |
| [x git meta blob](#x-git-meta-blob) | blob オブジェクトを出力 |


### x git meta info

現在の git リポジトリのメタ情報を出力


- **使用方法**:

```sh
x git meta info
```

### x git meta size

現在の git メタデータサイズを出力


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x git meta size -H](#x-git-meta-size-h) | git メタデータサイズを人が読みやすい形式で出力 |


### x git meta size -H

git メタデータサイズを人が読みやすい形式で出力


- **使用方法**:

```sh
x git meta size -H
```

### x git meta id

オブジェクトのハッシュ ID を出力


- **使用方法**:

```sh
x git meta id <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | オブジェクトを指定します。デフォルトは HEAD |


### x git meta branch

現在のブランチ名を出力


- **使用方法**:

```sh
x git meta branch
```

### x git meta tag

現在の HEAD に対応する git タグ名を出力


- **使用方法**:

```sh
x git meta tag
```

### x git meta name

メタ設定名を出力


- **使用方法**:

```sh
x git meta name
```

### x git meta owner

設定の origin オーナーを出力


- **使用方法**:

```sh
x git meta owner
```

### x git meta path

設定の origin リポジトリパスを出力


- **使用方法**:

```sh
x git meta path
```

### x git meta url

設定の origin URL を出力


- **使用方法**:

```sh
x git meta url
```

### x git meta root

メタデータのルートパスを出力


- **使用方法**:

```sh
x git meta root
```

### x git meta config

設定内容を表示


- **使用方法**:

```sh
x git meta config
```

### x git meta sizetop

git メタデータサイズを出力


- **使用方法**:

```sh
x git meta sizetop
```

### x git meta lastfetch

直近の fetch 時刻を出力


- **使用方法**:

```sh
x git meta lastfetch
```

### x git meta lastmodified

最終更新時刻を出力


- **使用方法**:

```sh
x git meta lastmodified
```

### x git meta sincelastfetch

現在時刻と直近の fetch 時刻との差を出力


- **使用方法**:

```sh
x git meta sincelastfetch
```

### x git meta sincelastmodified

現在時刻と最終更新時刻との差を出力


- **使用方法**:

```sh
x git meta sincelastmodified
```

### x git meta isclean

リポジトリがクリーンかどうかを返します


- **使用方法**:

```sh
x git meta isclean
```

### x git meta commit

すべてのコミットを出力


- **使用方法**:

```sh
x git meta commit
```

### x git meta blob

blob オブジェクトを出力


- **使用方法**:

```sh
x git meta blob
```