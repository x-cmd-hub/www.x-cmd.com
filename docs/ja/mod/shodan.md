---
url: /ja/mod/shodan.md
---
# x shodan

shodan のコマンドラインインターフェースは x-cmd により提供されており、主に posix shell、awk、curl を使用しています。


::: tip
- Shodan API キーの取得: https://account.shodan.io/
- 対話環境では `x shodan init` で設定を初期化できます。設定はローカルに保存されます。
- コマンド `x shodan --cfg key=<apikey>` を実行してアクセスキーを追加します。
:::


## 使用例

ポート 53/dns-udp および 443/https における IP アドレス 8.8.8.8 と 1.1.1.1 のポート情報を取得する

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

指定したホスト名 google.com と facebook.com の IP アドレスを検索する

```sh
x shodan dns res google.com facebook.com
```

ポート 22 のホストに関する情報をダウンロードする

```sh
x shodan host download port:22
```

ブラウザで Shodan のウェブサイトを開き、8.8.8.8:22 に関する関連情報を検索する

```sh
x shodan open 8.8.8.8:22
```

Shodan を使ってインターネット上のポート 443 および https プロトコルをクロールする

```sh
x shodan scan add --protocol https --port 443
```

ブラウザで Shodan のウェブサイトを開き、8.8.8.8:22 に関する関連情報を検索する

```sh
x shodan open 8.8.8.8:22
```

Shodan で baidu.com を検索し、facet（次元）"80" で結果を絞り込む

```sh
x shodan search --facet 80 baidu.com
```

指定したホスト名 google.com と facebook.com の IP アドレスを検索する

```sh
x shodan dns res google.com facebook.com
```

複数の地理的な場所から対象ホスト 8.8.8.8 および 4.4.4.4 に ping クエリを送信する

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

複数の地理的な場所から対象ホスト google.com に DNS クエリを送信する

```sh
x shodan geo dns google.com
```

ネットワークアラートの詳細を表示するインタラクティブ UI

```sh
x shodan alert ls
```

ターミナルテーブルでデータを表示する

```sh
x shodan alert trigger ll
```

指定したトリガーを指定した &lt;Alert ID&gt; に追加します。このトリガーは対象ホスト 8.8.8.8 のポート 22 を監視します。

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Shodan を使って Apple に関連するデータをいくつかダウンロードする（デフォルトは x_shodan_data.json ファイル）

```sh
x shodan download --limit 10 apple
```

ダウンロードしたデータからポート情報を抽出し、結果を CSV 形式で出力する

```sh
x shodan host csv -f x_shodan_data.json port
```

米国上場企業

```sh
x shodan entitydb ls
```

ネットワークデータベースで GOOGL Inc. の情報を検索する

```sh
x shodan entitydb search GOOGL
```

検索条件がポート 22 の場合の月ごとの検索回数を取得する

```sh
x shodan trend search port:22
```

あるプロパティのトップ値の分布を取得するために使用できるファセットのリストを返す

```sh
x shodan trend facets
```

80 に関連するクエリを検索する

```sh
x shodan query search 80
```

現在の IP アドレスを取得する

```sh
x shodan ip
```

8.8.8.8 に ping

```sh
x shodan ping 8.8.8.8
```
## はじめに



### Shodan について



Shodan は検索エンジンですが、ウェブページを探すのではなく、インターネットに接続されたデバイスやシステム（コンピューター、サーバー、ルーター、ウェブカメラ、信号機、スマートホーム機器など）を探します。IoT の「Google」と考えるなら、対象はウェブサイトではなくデバイスです。



Shodan の主な機能を示します:


- 接続中のデバイスに関する情報を示してくれます。Shodan はデバイスの場所、IP アドレス、動いている OS、開いているポート、稼働中のサービス、さらに誰がそのデバイスを運用しているかまで教えてくれます。
- セキュリティ上の脆弱性を見つけることもできます。ハッカーは Shodan を使って設定ミスや既知の脆弱性を持つデバイスを見つけられますが、セキュリティ研究者や企業も、自分のシステムの脆弱性を見つけて修正するために利用できます。
- インターネットへの接続の動向について洞察が得られます。研究者や企業では、Shodan を使って特定の種類のデバイスの普及率、その場所、活用状況を追跡できます。



Shodan は豊富な [API](https://developer.shodan.io/api) と各種言語の [SDKs](https://developer.shodan.io/api/clients) を提供しており、さらに開発したり使ったりするのに最適です。



## Python で実装された公式の Shodan CLI



公式の Shodan CLI は Python で実装されており、ユーザーは pip を使って[公式のインストール手順](https://help.shodan.io/command-line-interface/0-installation)に従って導入できます。



x-cmd もこのパッケージを用意しており、`x env use shodan` または `x env try shodan` を実行するだけで、公式の Python 版 `shodan` を利用できます。x-cmd が必要な Python 環境を自動で準備・管理するので、ユーザーが自分で Python を用意する必要はありません。



### このモジュールの目標と利点



このモジュールは POSIX shell、awk、curl で実装した Shodan CLI です。軽量で（Python や Node などの言語ランタイムは不要）、実装が透明で、拡張も容易です。



x-cmd の豊富なモジュール・パッケージのエコシステムを活用し、このモジュールを他のモジュールと組み合わせる取り組みを進めています。実現したいことは次のとおりです:


- OSV、CVE、CPE、CWE などのデータソースとの連携
- より豊かな、インタラクティブな Shodan レポートの生成
- LLM の分析・自動化能力を活用して、Shodan のデータをより深く理解できるようにする
- さらに ...

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan alert](/ja/mod/shodan/alert.md) | アラート管理 |
| [x shodan dns](/ja/mod/shodan/dns.md) | DNS の表示 |
| [x shodan entitydb](/ja/mod/shodan/entitydb.md) | 米国上場企業の情報を照会する |
| [x shodan geo](/ja/mod/shodan/geo.md) | 異なる地理領域のクラウドサーバーから ping コマンドや DNS リクエストを送信します。 |
| [x shodan trend](/ja/mod/shodan/trend.md) | Shodan Trends は Shodan の履歴結果の月ごとの内訳を提供します |
| [x shodan host](/ja/mod/shodan/host.md) | ドメイン情報の表示と検索 |
| [x shodan notifier](/ja/mod/shodan/notifier.md) | 通知の管理 |
| [x shodan httpheader](/ja/mod/shodan/httpheader.md) | Shodan API のリクエストヘッダー情報を表示する |
| [x shodan info](/ja/mod/shodan/info.md) | 現在のアカウントの API クレジット使用状況を表示する |
| [x shodan internetdb](/ja/mod/shodan/internetdb.md) | Shodan のネットワークデータベースで指定した IP アドレスの情報を調べる |
| [x shodan ip](/ja/mod/shodan/ip.md) | 現在の IP アドレスを取得する |
| [x shodan ping](/ja/mod/shodan/ping.md) | 複数の地理的な場所から対象ホストに ping を実行する |
| [x shodan open](/ja/mod/shodan/open.md) | ブラウザで Shodan のウェブサイトを開き、関連情報を検索する |
| [x shodan --](/ja/mod/shodan/--.md) | `x shodan host search` の短縮形 |
| [x shodan count](/ja/mod/shodan/count.md) | `x shodan host count` の短縮形 |
| [x shodan init](/ja/mod/shodan/init.md) | cfg 設定を初期化する |
| [x shodan profile](/ja/mod/shodan/profile.md) | 現在のアカウントの状態を表示する |
| [x shodan stream](/ja/mod/shodan/stream.md) | TODO |
| [x shodan scan](/ja/mod/shodan/scan.md) | スキャン管理 |
| [x shodan cve](/ja/mod/shodan/cve.md) | 特定の製品に脆弱性が関連付けられているか確認する |
| [x shodan cpe](/ja/mod/shodan/cpe.md) | 指定した製品に基づいて CPE 2.3 辞書を取得する |
| [x shodan query](/ja/mod/shodan/query.md) | クエリ検索 |
| [x shodan ddgo](/ja/mod/shodan/ddgo.md) | DuckDuckGo を使って shodan の公式サイトでソフトウェアに関する情報を検索する |
| [x shodan ddai](/ja/mod/shodan/ddai.md) | DuckDuckGo と AI モジュールを使って shodan ソフトウェアに関するコンテンツリストを要約する |
| [x shodan cfg](/ja/mod/shodan/cfg.md) | cfg を使う |
