---
url: /ja/mod/docker/alpine.md
---
# x docker alpine

Alpine ベースのアプリケーションサンドボックス


::: info 主な目的:
- アプリケーションの高速実行: Alpine の apk パッケージマネージャーが提供する約 3 万個のアプリケーション、および Go、Rust、Node/Deno/Bun、pip などのエコシステムから得られる大量のアプリケーションを高速に実行すること。初回実行時は必要に応じてローカルイメージを構築し、以降の実行ではキャッシュを使用するため、効率が向上します。
- アプリケーションのサンドボックス: 分離された実行環境を提供し、アプリケーションの安全性を確保してホストシステムへの影響を防ぐこと。



今後の計画:
- Podman などのコンテナランタイムへの対応
- x-cmd、pixi、adsf、pkgx などのツールを適切な形で統合し、機能を拡張すること
:::

::: tip
この機能は実験的なテスト段階にあります。不安定な可能性があり、将来のリリースで大きな変更が行われる場合があります。
:::


## 使用例

typeinc を実行してタイピング速度と正確さをテストする

```sh
xd alp typeinc
```

Google 公式の gemini-cli ツールを使い、コマンドラインから Gemini モデルと対話する

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

bing.com の ASN とルーティング情報を調べる

```sh
xd alp asn -n bing.com
```

複数のドメインの登録状況と利用可否を分析する

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

firework を実行してターミナルで美しい花火を楽しむ（コンテナ内で cargo を使い firework-rs プロジェクトからソースを取得してビルドする）

```sh
xd alp cargo/firework-rs:firework
```

ASCII 文字情報を YAML 形式で yq にパイプして処理する

```sh
x ascii --yml | xd alp yq
```

## 使用方法

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェアの利用可能コマンド |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | "x docker alpine" で作成したイメージの管理（xal- 接頭辞のイメージ） |
| [x docker alpine ps](#x-docker-alpine-ps) | "x docker alpine" で作成したコンテナの表示（xal- 接頭辞のコンテナ） |
| [x docker alpine fz](#x-docker-alpine-fz) | fzf による対話型 Docker 管理インターフェース。コンテナとイメージにすばやくアクセスできる |
| [x docker alpine snap](#x-docker-alpine-snap) | 指定したパッケージを実行する。ローカルにイメージがない場合は自動的にビルドされます |


### x docker alpine image

"x docker alpine" で作成したイメージの管理（xal- 接頭辞のイメージ）


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | イメージの一覧 |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | 指定した Docker イメージが存在するか確認する |
| [x docker alpine image id](#x-docker-alpine-image-id) | 指定した Docker イメージのイメージ ID を取得する |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | ローカルのすべての Docker イメージのイメージ ID を一覧する |


### x docker alpine image ls

イメージの一覧


- **使用方法**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

指定した Docker イメージが存在するか確認する


- **使用例**:

イメージ "alpine:latest" が存在するか確認する

```sh
x docker image exist alpine:latest
```

- **使用方法**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker alpine image id

指定した Docker イメージのイメージ ID を取得する


- **使用例**:

イメージ alpine:latest の ID を取得する

```sh
x docker image id alpine:latest
```

- **使用方法**:

```sh
x docker alpine|alp image|img id <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker alpine image lsid

ローカルのすべての Docker イメージのイメージ ID を一覧する


- **使用方法**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

"x docker alpine" で作成したコンテナの表示（xal- 接頭辞のコンテナ）


- **使用方法**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

fzf による対話型 Docker 管理インターフェース。コンテナとイメージにすばやくアクセスできる



::: tip
- ctrl-w: プレビューの折り返し表示の切り替え
- ctrl-r: プレビューサイズの変更または非表示
- ctrl-s/tab: ビューの切り替え（イメージ/コンテナ）
- enter: アクションメニューの開く
:::


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | 実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します |


### x docker alpine fz img

ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います


- **使用方法**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します


- **使用方法**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

指定したパッケージを実行する。ローカルにイメージがない場合は自動的にビルドされます


- **使用方法**:

```sh
x docker alpine|alp snap <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェアの利用可能コマンド |
