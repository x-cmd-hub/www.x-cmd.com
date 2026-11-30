---
url: /ja/mod/docker/daemon.md
---
# x docker daemon

Docker デーモンを管理し、プロキシ、レジストリのリソース、再起動を設定できます。


::: info
このコマンドは docker デーモンを設定するため /etc/docker/daemon.json を変更します。そのため実行には sudo モジュールを使用します。
:::


## 使用例

docker のミラーを "https://docker.m.daocloud.io" に設定する

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

設定されたミラーを表示する

```sh
x docker daemon mirror info
```

デーモンのプロキシを 127.0.0.1:7070 に設定する

```sh
x docker daemon proxy set 127.0.0.1:7070
```

デーモンのプロキシを解除する

```sh
x docker daemon proxy unset
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | このモジュールは `/etc/docker/daemon.json` を編集してレジストリソースを変更します。反映には再起動が必要です。 |
| [x docker daemon proxy](#x-docker-daemon-proxy) | docker daemon のプロキシ設定を管理 |
| [x docker daemon restart](#x-docker-daemon-restart) | Docker デーモンの再起動は高リスクな操作です。実行中または一時停止中のコンテナはすべて停止されます。 |


### x docker daemon mirror

このモジュールは `/etc/docker/daemon.json` を編集してレジストリソースを変更します。反映には再起動が必要です。


- **使用例**:

docker ミラーを "https://docker.m.daocloud.io" に設定

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

ミラーを解除

```sh
x docker daemon mirror unset
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | ミラーを設定 |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | ミラーを解除 |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | 設定したミラーを表示 |


### x docker daemon mirror set

ミラーを設定


- **使用例**:

docker ミラーを "https://docker.m.daocloud.io" に設定

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **使用方法**:

```sh
x docker daemon|d mirror set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーのパス |


### x docker daemon mirror unset

ミラーを解除


- **使用方法**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

設定したミラーを表示


- **使用方法**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

docker daemon のプロキシ設定を管理


- **使用例**:

daemon プロキシを 127.0.0.1:7070 に設定

```sh
x docker daemon proxy set 127.0.0.1:7070
```

daemon プロキシを解除

```sh
x docker daemon proxy unset
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | daemon プロキシを設定 |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | daemon プロキシを解除 |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | daemon プロキシ設定を表示 |


### x docker daemon proxy set

daemon プロキシを設定


- **使用例**:

daemon プロキシを 127.0.0.1:7070 に設定

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **使用方法**:

```sh
x docker daemon|d proxy set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロキシのパス |


### x docker daemon proxy unset

daemon プロキシを解除


- **使用方法**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

daemon プロキシ設定を表示


- **使用方法**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Docker デーモンの再起動は高リスクな操作です。実行中または一時停止中のコンテナはすべて停止されます。


- **使用方法**:

```sh
x docker daemon|d restart
```