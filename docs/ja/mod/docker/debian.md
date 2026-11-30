---
url: /ja/mod/docker/debian.md
---
# x docker debian

Debian ベースのアプリケーションサンドボックス


::: tip
この機能は実験的なテスト段階にあります。不安定である可能性があり、将来のバージョンで大幅に変更される可能性があります。
:::


## 使用例

typeinc を実行してタイピング速度と正確さをテストする

```sh
xd deb typeinc
```

Google 公式の gemini-cli ツールを使い、コマンドラインから Gemini モデルと対話する

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

bing.com の ASN とルーティング情報を調べる

```sh
xd deb asn -n bing.com
```

複数のドメインの登録状況と利用可否を分析する

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

firework を実行して、ターミナルで美しい花火を楽しむ（コンテナ内で cargo を使い firework-rs プロジェクトから取得してビルドする）

```sh
xd deb cargo/firework-rs:firework
```

ASCII 文字情報を YAML 形式で yq にパイプラインして処理させる

```sh
x ascii --yml | xd deb yq
```

## 使用方法

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェアの可用コマンド |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | "x docker debian" で作成したイメージの管理（xde- で始まるイメージ） |
| [x docker debian ps](#x-docker-debian-ps) | "x docker debian" で作成したコンテナの表示（xde- で始まるコンテナ） |
| [x docker debian fz](#x-docker-debian-fz) | fzf を用いた対話的な Docker 管理インターフェース。コンテナとイメージにすばやくアクセスできます |
| [x docker debian snap](#x-docker-debian-snap) | 指定したパッケージを実行します。ローカルにイメージがない場合は自動的にビルドされます |


### x docker debian image

"x docker debian" で作成したイメージの管理（xde- で始まるイメージ）


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | イメージの一覧 |
| [x docker debian image exist](#x-docker-debian-image-exist) | 指定した Docker イメージが存在するか確認する |
| [x docker debian image id](#x-docker-debian-image-id) | 指定した Docker イメージのイメージ ID を取得する |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | ローカルのすべての Docker イメージのイメージ ID を一覧する |


### x docker debian image ls

イメージの一覧


- **使用方法**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

指定した Docker イメージが存在するか確認する


- **使用例**:

イメージ "alpine:latest" が存在するか確認する

```sh
x docker image exist alpine:latest
```

- **使用方法**:

```sh
x docker debian|deb image|img exist <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker debian image id

指定した Docker イメージのイメージ ID を取得する


- **使用例**:

イメージ alpine:latest の ID を取得する

```sh
x docker image id alpine:latest
```

- **使用方法**:

```sh
x docker debian|deb image|img id <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イメージ名（例: alpine:latest）。タグを省略した場合は "latest" が既定になります。 |


### x docker debian image lsid

ローカルのすべての Docker イメージのイメージ ID を一覧する


- **使用方法**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

"x docker debian" で作成したコンテナの表示（xde- で始まるコンテナ）


- **使用方法**:

```sh
x docker debian|deb ps
```

### x docker debian fz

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
| [x docker debian fz img](#x-docker-debian-fz-img) | ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | 実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します |


### x docker debian fz img

ローカル Docker イメージを対話的に閲覧・選択し、実行や削除などの操作を行います


- **使用方法**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

実行中のコンテナを対話的に一覧表示し、exec、stop、inspect などの一般的な操作を実行します


- **使用方法**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

指定したパッケージを実行します。ローカルにイメージがない場合は自動的にビルドされます


- **使用方法**:

```sh
x docker debian|deb snap <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ソフトウェアの利用可能コマンド |
