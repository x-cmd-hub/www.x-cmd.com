---
url: /ja/mod/docker/fedora.md
---
# x docker fedora

Fedora ベースのアプリケーションサンドボックス


::: tip
この機能は実験的なテスト段階にあります。不安定である可能性があり、将来のバージョンで大幅に変更される可能性があります。
:::


## 使用例

typeinc を実行してタイピング速度と正確さをテストする

```sh
xd fed typeinc
```

Google 公式の gemini-cli ツールを使い、コマンドラインから Gemini モデルと対話する

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

bing.com の ASN とルーティング情報を調べる

```sh
xd fed asn -n bing.com
```

複数のドメインの登録状況と利用可否を分析する

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

firework を実行して、ターミナルで美しい花火を楽しむ（コンテナ内で cargo を使い firework-rs プロジェクトから取得してビルドする）

```sh
xd fed cargo/firework-rs:firework
```

ASCII 文字情報を YAML 形式で yq にパイプラインして処理させる

```sh
x ascii --yml | xd fed yq
```

## 使用方法

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェアの可用コマンド |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | "x docker fedora" で作成したイメージの管理（xfe- で始まるイメージ） |
| [x docker fedora ps](#x-docker-fedora-ps) | "x docker fedora" で作成したコンテナの表示（xfe- で始まるコンテナ） |
| [x docker fedora fz](#x-docker-fedora-fz) | fzf を用いた対話的な Docker 管理インターフェース。コンテナとイメージにすばやくアクセスできます |
| [x docker fedora snap](#x-docker-fedora-snap) | 指定したパッケージを実行します。ローカルにイメージがない場合は自動的にビルドされます |


### x docker fedora image

"x docker fedora" で作成したイメージの管理（xfe- で始まるイメージ）


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | イメージの一覧 |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | 指定した Docker イメージが存在するか確認する |
| [x docker fedora image id](#x-docker-fedora-image-id) | 指定した Docker イメージのイメージ ID を取得する |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | ローカルのすべての Docker イメージのイメージ ID を一覧する |


### x docker fedora image ls

イメージの一覧


- **使用方法**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

指定した Docker イメージが存在するか確認する


- **使用例**:

イメージ "alpine:latest" が存在するか確認する

```sh
x docker image exist alpine:latest
```

- **使用方法**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker fedora image id

指定した Docker イメージのイメージ ID を取得する


- **使用例**:

イメージ alpine:latest の ID を取得する

```sh
x docker image id alpine:latest
```

- **使用方法**:

```sh
x docker fedora|fed image|img id <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker fedora image lsid

ローカルのすべての Docker イメージのイメージ ID を一覧する


- **使用方法**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

"x docker fedora" で作成したコンテナの表示（xfe- で始まるコンテナ）


- **使用方法**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

fzf を用いた対話的な Docker 管理インターフェース。コンテナとイメージにすばやくアクセスできます



::: tip
- ctrl-w: プレビューの折り返し表示の切り替え
- ctrl-r: プレビューサイズの変更または非表示
- ctrl-s/tab: ビューの切り替え（イメージ/コンテナ）
- enter: アクションメニューの開く
:::


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker fedora fz img](#x-docker-fedora-fz-img) | ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | 実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します |


### x docker fedora fz img

ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います


- **使用方法**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します


- **使用方法**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

指定したパッケージを実行します。ローカルにイメージがない場合は自動的にビルドされます


- **使用方法**:

```sh
x docker fedora|fed snap <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェアの利用可能コマンド |
