---
url: /ja/mod/docker/mirror.md
---
# x docker mirror

デフォルトミラーを設定し、このソースまたは指定したソースからイメージを取得します

## 使用例

"docker.m.daocloud.io" をイメージ取得のデフォルトミラーに設定する

```sh
x docker mirror set "docker.m.daocloud.io"
```

デフォルトミラーからイメージを取得する

```sh
x docker mirror pull hello-world
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Docker デーモンを変更せずにイメージソースからイメージをダウンロードする方法を提供します。 |
| [x docker mirror set](#x-docker-mirror-set) | イメージ pull のデフォルトミラーを設定する |
| [x docker mirror unset](#x-docker-mirror-unset) | ミラーの設定を解除する |
| [x docker mirror get](#x-docker-mirror-get) | 現在設定されているデフォルトミラーを取得する |


### x docker mirror pull

Docker デーモンを変更せずにイメージソースからイメージをダウンロードする方法を提供します。



::: info 原理: まずミラーサイトからイメージをダウンロードし、その後タグを変更します (例: codeberg.org/x-cmd/alpine:latest をダウンロードし、alpine:latest に変更する)。
Docker プロキシとイメージソースを変更したい場合は、`x docker daemon proxy` または `x docker daemon mirror` を使用できます。
:::


- **使用例**:

codeberg.org/x-cmd から kali-rolling:latest イメージを取得する

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Docker ミラーを https://docker.m.daocloud.io に設定する

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

"docker.m.daocloud.io" を `x docker mirror pull` のデフォルトミラーに設定する。この設定は `x docker mirror pull` にのみ影響する

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **使用方法**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | ミラー URL |


### x docker mirror set

イメージ pull のデフォルトミラーを設定する


- **使用方法**:

```sh
x docker mirror set
```

### x docker mirror unset

ミラーの設定を解除する


- **使用方法**:

```sh
x docker mirror unset
```

### x docker mirror get

現在設定されているデフォルトミラーを取得する


- **使用方法**:

```sh
x docker mirror get
```