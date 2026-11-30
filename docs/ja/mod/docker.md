---
url: /ja/mod/docker.md
---
# x docker

ネイティブ Docker コマンドを x-cmd でラップし、対話型 UI とショートカットコマンドを提供してコンテナとイメージの管理を簡素化し、開発者と DevOps のワークフローを改善します。


::: tip
対話型環境では既定で `alias xd='x docker'` というエイリアスが設定されています
:::


## 使用例

ECR から ubuntu イメージを取得する

```sh
x docker ecpull ubuntu
```

新しいコンテナを起動して x-cmd をインストールしますが、rc ファイルは変更されません。既定では x-cmd は起動しないため、`x-cmd` を手動で実行する必要があります

```sh
x docker run -x [OPTIONS] <IMAGE>
```

実行中のコンテナに x-cmd をインストールしてコマンドを実行します。rc ファイルの変更を試みます

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

fzf をPowered とする対話型の Docker 管理インターフェース。コンテナと images にすばやくアクセスできます

```sh
xd fz
```

ECR から alpine イメージを取得する

```sh
x docker ecpull alpine
```

typeinc を実行して、入力速度と正確さをテストします

```sh
xd alp typeinc
```

bing.com の ASN とルーティング情報を調べます

```sh
xd alp asn -n bing.com
```

ASCII の出力を YAML ストリームとしてコンテナ内で動作する yq にパイプします

```sh
x ascii --yml | xd alp yq
```

## 使用方法

```sh
x docker [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `docker` のサブコマンドまたはオプションを拡張する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker lz](/ja/mod/docker/lz.md) | lazydocker の TUI を通じて Docker のコンテナ・イメージ・ネットワークなどを管理 |
| [x docker fz](/ja/mod/docker/fz.md) | fzf をPowered とする対話型の Docker 管理インターフェース。コンテナと-images にすばやくアクセスできます |
| [x docker alpine](/ja/mod/docker/alpine.md) | Alpine ベースのアプリケーションサンドボックス |
| [x docker ubuntu](/ja/mod/docker/ubuntu.md) | Ubuntu ベースのアプリケーションサンドボックス |
| [x docker kali](/ja/mod/docker/kali.md) | Kali ベースのアプリケーションサンドボックス |
| [x docker debian](/ja/mod/docker/debian.md) | Debian ベースのアプリケーションサンドボックス |
| [x docker fedora](/ja/mod/docker/fedora.md) | Fedora ベースのアプリケーションサンドボックス |
| [x docker daemon](/ja/mod/docker/daemon.md) | Docker デーモンを管理し、プロキシ、レジストリのリソース、再起動を設定できます。 |
| [x docker mirror](/ja/mod/docker/mirror.md) | デフォルトミラーを設定し、このソースまたは指定したソースからイメージを取得します |
| [x docker setup](/ja/mod/docker/setup.md) | Docker コンテナに x-cmd を注入する |
| [x docker refit](/ja/mod/docker/refit.md) | 指定した Docker イメージを再ビルドする |
| [x docker snap](/ja/mod/docker/snap.md) | 指定したパッケージを実行します。ローカルにイメージがない場合は自動的にビルドされます |
| [x docker snapx](/ja/mod/docker/snapx.md) | 指定したコンテナに対話模式下で入り、コマンドを実行します。 |
| [x docker image](/ja/mod/docker/image.md) | イメージの管理 |
| [x docker images](/ja/mod/docker/images.md) | イメージの一覧表示 |
| [x docker ecpull](/ja/mod/docker/ecpull.md) | Amazon ECR から Docker のベースイメージを取得する |
| [x docker container](/ja/mod/docker/container.md) | コンテナの��理 |
| [x docker ps](/ja/mod/docker/ps.md) | コンテナの一覧表示 |
| [x docker run](/ja/mod/docker/run.md) | イメージから新しいコンテナを作成して実行する |
| [x docker exec](/ja/mod/docker/exec.md) | 実行中のコンテナでコマンドを実行する |
| [x docker network](/ja/mod/docker/network.md) | ネットワークの管理 |
| [x docker info](/ja/mod/docker/info.md) | システム全体の情報を表示する |
| [x docker init](/ja/mod/docker/init.md) | 対話型プロンプトで Docker モジュールの設定を初期化する |
| [x docker cfg](/ja/mod/docker/cfg.md) | Docker モジュール関連の設定ファイルと設定を管理 |
| [x docker cur](/ja/mod/docker/cur.md) | 現在の Docker セッションの既定値を管理 |
