---
url: /ja/mod/cve/data.md
---
# x cve data

ローカルの CVE キャッシュを管理し、その場所・状態・ベース URL を照会する

## 使用例

キャッシュの場所、ミラー、年ごとのファイルの古さを表示

```sh
x cve data status
```

マニフェストとすべての年份ファイルを並行して更新

```sh
x cve data update
```

キャッシュのルートディレクトリを表示

```sh
x cve data root
```

fetcher が通信する上流のベース URL を表示

```sh
x cve data base
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | キャッシュディレクトリ、ミラー、年ごとのファイルの古さを表示（デフォルトのサブコマンド） |
| [x cve data update](#x-cve-data-update) | マニフェストとすべての年份ファイルを更新（HTTP/2 並行） |
| [x cve data root](#x-cve-data-root) | ディスク上のキャッシュルートパスを表示 |
| [x cve data index](#x-cve-data-index) | ディスク上の index.tsv パスを表示 |
| [x cve data year](#x-cve-data-year) | 指定した年のディスク上の cve-YYYY.tsv パスを表示 |
| [x cve data base](#x-cve-data-base) | 上流のベース URL を表示（--tag / --ghproxy に依存） |
| [x cve data ensure-index](#x-cve-data-ensure-index) | index.tsv が存在しないか古い場合にダウンロード（TTL 1 日） |
| [x cve data ensure-year](#x-cve-data-ensure-year) | cve-YYYY.tsv が存在しないか古い場合にダウンロード（当年は TTL 1 日、往年は 30 日） |
| [x cve data ensure-years](#x-cve-data-ensure-years) | 1 回の curl 呼び出しで複数年をまとめてダウンロード（HTTP/2 マルチプレiplex） |
| [x cve data fetch](#x-cve-data-fetch) | 単一の URL をファイルに取得（上級者向けインターフェース） |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | 複数の URL を並列取得（上級者向けインターフェース） |


### x cve data status

キャッシュディレクトリ、ミラー、年ごとのファイルの古さを表示（デフォルトのサブコマンド）


- **使用方法**:

```sh
x cve data status
```

### x cve data update

マニフェストとすべての年份ファイルを更新（HTTP/2 並行）


- **使用方法**:

```sh
x cve data update|refresh
```

### x cve data root

ディスク上のキャッシュルートパスを表示


- **使用方法**:

```sh
x cve data root
```

### x cve data index

ディスク上の index.tsv パスを表示


- **使用方法**:

```sh
x cve data index
```

### x cve data year

指定した年のディスク上の cve-YYYY.tsv パスを表示


- **使用方法**:

```sh
x cve data year <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 4 桁の年（例：2024） |


### x cve data base

上流のベース URL を表示（--tag / --ghproxy に依存）


- **使用方法**:

```sh
x cve data base
```

### x cve data ensure-index

index.tsv が存在しないか古い場合にダウンロード（TTL 1 日）


- **使用方法**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

cve-YYYY.tsv が存在しないか古い場合にダウンロード（当年は TTL 1 日、往年は 30 日）


- **使用方法**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

1 回の curl 呼び出しで複数年をまとめてダウンロード（HTTP/2 マルチプレiplex）


- **使用方法**:

```sh
x cve data ensure-years
```

### x cve data fetch

単一の URL をファイルに取得（上級者向けインターフェース）


- **使用方法**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

複数の URL を並列取得（上級者向けインターフェース）


- **使用方法**:

```sh
x cve data fetch-parallel
```