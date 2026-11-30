---
url: /ja/mod/docker/image.md
---
# x docker image

イメージの管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | イメージの一覧 |
| [x docker image exist](#x-docker-image-exist) | 指定した Docker イメージが存在するか確認する |
| [x docker image id](#x-docker-image-id) | 指定した Docker イメージのイメージ ID を取得する |
| [x docker image lsid](#x-docker-image-lsid) | ローカルのすべての Docker イメージのイメージ ID を一覧する |


### x docker image ls

イメージの一覧


- **使用方法**:

```sh
x docker image|img ls
```

### x docker image exist

指定した Docker イメージが存在するか確認する


- **使用例**:

イメージ "alpine:latest" が存在するか確認する

```sh
x docker image exist alpine:latest
```

- **使用方法**:

```sh
x docker image|img exist <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker image id

指定した Docker イメージのイメージ ID を取得する


- **使用例**:

イメージ alpine:latest の ID を取得する

```sh
x docker image id alpine:latest
```

- **使用方法**:

```sh
x docker image|img id <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker image lsid

ローカルのすべての Docker イメージのイメージ ID を一覧する


- **使用方法**:

```sh
x docker image|img lsid
```