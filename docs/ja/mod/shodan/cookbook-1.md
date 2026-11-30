---
url: /ja/mod/shodan/cookbook-1.md
---

# x shodan - Shodan コマンドラインインターフェース

`x shodan` は `x-cmd` をベースにした Shodan のコマンドラインインターフェースで、Shodan API を便利に使ってネットワーク情報を検索・解析できます。主として posix shell、awk、curl で実装されています。

## 初期設定と API キー

`x shodan` を使い始める前に Shodan の API キーが必要です。[Shodan の公式サイト](https://account.shodan.io/) で取得できます。

キーを手に入けたら、2 通りの方法で設定できます。

**方法 1: 対話式での初期化**

`x shodan init` コマンドを実行すると、API キーの入力を案内し、ローカルの設定ファイルに保存してくれます。

```bash
x shodan init
```

**方法 2: コマンドラインでの設定**

`--cfg` パラメータで API キーを直接指定します:

```bash
x shodan --cfg key=<your_API_key>
```

`--cfg` パラメータでプロキシを設定することもできます:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

現在の設定を確認します:

```bash
x shodan --cfg cat
```

## 主な機能

`x shodan` は豊富な機能を備えていて、Shodan API のほとんどの機能をカバーしています。例:

### ホスト情報の検索

`host` コマンドでホスト情報を検索します。さまざまな検索条件を指定できます。

```bash
x shodan host <search_keyword>
```

たとえば、ポート 22 が開いているすべてのホストを検索するなら、こうします:

```bash
x shodan host port:22
```

`--|search` コマンドは `x shodan host search` のショートカットです:

```bash
x shodan --|search port:22
```

`--facet` パラメータで、要約を取りたい属性を指定できます:

```bash
x shodan --|search --facet country,os port:22
```

すべての検索ファセットを一覧表示します:

```bash
x shodan --|search facet
```

検索で絞り込めるオプションをすべて一覧表示します:

```bash
x shodan --|search filter
```

### 現在の IP アドレスの取得

`ip` コマンドまたは `myip` コマンドで、現在のホストの外部 IP アドレスを取得します:

```bash
x shodan ip
```

### Internet Database (InternetDB) の照会

`idb` コマンドまたは `internetdb` コマンドで、指定した IP アドレスの情報を Shodan の Internet データベースから照会します:

```bash
x shodan idb <IP_address>  # 例: x shodan idb 8.8.8.8
```

IP アドレスを指定しない場合は、プログラムが自動的に `x shodan ip` で現在のホストの外部 IP を取得して照会します。

### DNS 照会

`dns` コマンドで、ドメイン名に対応する IP アドレスを照会します:

```bash
x shodan dns res <domain>  # 例: x shodan dns res google.com
```

### DuckDuckGo で Shodan を検索

`x shodan` は、Shodan の公式サイトで情報を検索するための DuckDuckGo 用のショートカットを 2 つ備えています:

- `x shodan :|ddgo <keyword>`: Shodan の公式サイトで関連情報を検索します。
- `x shodan ::|ddai <keyword>`: DuckDuckGo と AI モジュールを使い、Shodan ソフトウェアに関する内容を要約します。

### その他の機能

`x shodan` にはこのほか多くの機能があります。例:

::::ul
:::li スキャンの管理 (scan)
Shodan のスキャンの作成、管理、閲覧
:::

:::li ネットワークアラートの管理 (alert)
ネットワークアラートの作成、管理、閲覧
:::

:::li トレンド分析 (trend)
Shodan の履歴を月ごとに分析したものを閲覧
:::

:::li CVE チェック (cve)
特定の製品に脆弱性がないか確認
:::

:::li CPE 照会 (cpe)
指定した製品に基づいて CPE 2.3 辞書を取得
:::

:::li 位置情報の取得 (geo)
異なる地理的位置から ping や DNS 照会を行う
:::

:::li クエリ検索 (query)
高度な検索クエリを実行
:::

:::li アカウント管理 (account management)
アカウントの状態の確認やプロキシの設定など
:::
::::

## 詳細情報

より詳しい使い方や例については `x shodan --help` コマンドを参照するか、[x-cmd ドキュメント](https://x-cmd.com/)（準備中）をご覧ください。

::: warning
Shodan API の利用には、その利用規約とポリシーに従う必要がある点に注意してください
:::
