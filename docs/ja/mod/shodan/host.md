---
url: /ja/mod/shodan/host.md
---
# x shodan host

ドメイン情報の表示と検索

## 使用例

Shodan を使って Apple に関するデータをダウンロードする。(デフォルトは x_shodan_data.json ファイル)

```sh
x shodan download --limit 10 apple
```

ダウンロードしたデータからポート情報を抽出し、結果を CSV 形式で出力する。

```sh
x shodan host csv -f x_shodan_data.json port
```

Shodan ツールを使って指定したホスト (8.8.8.8) の情報を一覧表示する

```sh
x shodan host ls 8.8.8.8
```

Shodan で baidu.com を検索し、ファセット（次元）"80" で結果を絞り込む

```sh
x shodan search --facet 80 baidu.com
```

結果の総数を返します

```sh
x shodan host count google.com
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | 情報を閲覧するためのインタラクティブな UI |
| [x shodan host ll](#x-shodan-host-ll) | 情報を閲覧するためのターミナルテーブル |
| [x shodan host csv](#x-shodan-host-csv) | JSON データを CSV 形式に変換し、関連情報を抽出する |
| [x shodan host count](#x-shodan-host-count) | 結果の総数を返します |
| [x shodan host search](#x-shodan-host-search) | Shodan でホストを検索する |
| [x shodan host download](#x-shodan-host-download) | 検索結果をダウンロードして JSON ファイルに保存する |


### x shodan host ls

情報を閲覧するためのインタラクティブな UI


- **使用方法**:

```sh
x shodan host ls
```

### x shodan host ll

情報を閲覧するためのターミナルテーブル


- **使用方法**:

```sh
x shodan host ll
```

### x shodan host csv

JSON データを CSV 形式に変換し、関連情報を抽出する


- **使用方法**:

```sh
x shodan host csv [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | JSON ファイルまたはアーカイブファイルのパス |


### x shodan host count

結果の総数を返します


- **使用方法**:

```sh
x shodan host count
```

### x shodan host search

Shodan でホストを検索する


- **使用方法**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Shodan の検索クエリ |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--facet` | 要約情報を取得するプロパティのコンマ区切りリスト |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | すべての検索ファセットを一覧表示する |
| [x shodan host search filter](#x-shodan-host-search-filter) | 検索中に利用可能なすべてのフィルタオプションを一覧表示する |


### x shodan host search facet

すべての検索ファセットを一覧表示する


- **使用方法**:

```sh
x shodan host search facet
```

### x shodan host search filter

検索中に利用可能なすべてのフィルタオプションを一覧表示する


- **使用方法**:

```sh
x shodan host search filter
```

### x shodan host download

検索結果をダウンロードして JSON ファイルに保存する


- **使用方法**:

```sh
x shodan host download [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 検索クエリ |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--limit` | ダウンロードする項目数の最大値。 |
| `--all` | すべてダウンロードする |
| `--file` | ファイル名 |
