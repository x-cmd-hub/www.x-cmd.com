---
url: /ja/mod/cwe/data.md
---
# x cwe data

ローカルの CWE キャッシュを管理し、場所・状態・ベース URL を照会する

## 使用例

キャッシュの場所、ミラー、カタログの経過日数を表示する

```sh
x cwe data status
```

MITRE からカタログを再ダウンロードする

```sh
x cwe data update
```

キャッシュのルートディレクトリを表示する

```sh
x cwe data root
```

取得処理が接続する上流のベース URL を表示する

```sh
x cwe data base
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | キャッシュディレクトリ、ミラー、カタログの経過日数を表示する（デフォルトのサブコマンド） |
| [x cwe data update](#x-cwe-data-update) | MITRE からカタログを更新する（再ダウンロードを強制） |
| [x cwe data root](#x-cwe-data-root) | ディスク上のキャッシュのルートパスを表示する |
| [x cwe data csv](#x-cwe-data-csv) | キャッシュされた 2000.csv のディスク上のパスを表示する |
| [x cwe data zip](#x-cwe-data-zip) | キャッシュされた 2000.csv.zip のディスク上のパスを表示する |
| [x cwe data base](#x-cwe-data-base) | 上流のベース URL を表示する（--tag に依存） |
| [x cwe data ensure](#x-cwe-data-ensure) | カタログがない、または古い場合はダウンロードする（TTL 30 日） |
| [x cwe data fetch](#x-cwe-data-fetch) | 単一の URL をファイルに取得する（エスケープハッチ） |


### x cwe data status

キャッシュディレクトリ、ミラー、カタログの経過日数を表示する（デフォルトのサブコマンド）


- **使用方法**:

```sh
x cwe data status
```

### x cwe data update

MITRE からカタログを更新する（再ダウンロードを強制）


- **使用方法**:

```sh
x cwe data update|refresh
```

### x cwe data root

ディスク上のキャッシュのルートパスを表示する


- **使用方法**:

```sh
x cwe data root
```

### x cwe data csv

キャッシュされた 2000.csv のディスク上のパスを表示する


- **使用方法**:

```sh
x cwe data csv
```

### x cwe data zip

キャッシュされた 2000.csv.zip のディスク上のパスを表示する


- **使用方法**:

```sh
x cwe data zip
```

### x cwe data base

上流のベース URL を表示する（--tag に依存）


- **使用方法**:

```sh
x cwe data base
```

### x cwe data ensure

カタログがない、または古い場合はダウンロードする（TTL 30 日）


- **使用方法**:

```sh
x cwe data ensure
```

### x cwe data fetch

単一の URL をファイルに取得する（エスケープハッチ）


- **使用方法**:

```sh
x cwe data fetch
```