---
url: /ja/mod/gddy/domain.md
---
# x gddy domain

ドメイン管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | ドメインを取得する Shopper ID |
| [x gddy domain available](#x-gddy-domain-available) | 指定したドメインが取得可能かどうかを判定する (この API を利用するにはアカウントに 20 個以上のドメインが必要) |
| [x gddy domain info](#x-gddy-domain-info) | 指定したドメインの詳細を取得する |
| [x gddy domain record](#x-gddy-domain-record) | レコード管理 |


### x gddy domain ls

ドメインを取得する Shopper ID


- **使用方法**:

```sh
x gddy domain ls
```

### x gddy domain available

指定したドメインが取得可能かどうかを判定する (この API を利用するにはアカウントに 20 個以上のドメインが必要)


- **使用方法**:

```sh
x gddy domain available <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 可用性を調べるドメイン名 |


### x gddy domain info

指定したドメインの詳細を取得する


- **使用方法**:

```sh
x gddy domain info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 詳細を取得するドメイン名 |


### x gddy domain record

レコード管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | 指定した DNS レコードを指定したドメインに追加する |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | 対話型 UI で指定したドメインの DNS レコードを取得する |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | ターミナルテーブルで指定したドメインの DNS レコードを取得する |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | 指定したタイプと名前で指定したドメインを編集する |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | 指定したタイプと名前で指定したドメインのすべての DNS レコードを削除する |


### x gddy domain record add

指定した DNS レコードを指定したドメインに追加する


- **使用方法**:

```sh
x gddy domain record add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | DNS レコードを追加するドメイン |


### x gddy domain record ls

対話型 UI で指定したドメインの DNS レコードを取得する


- **使用方法**:

```sh
x gddy domain record ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | DNS レコードを取得するドメイン |


### x gddy domain record ll

ターミナルテーブルで指定したドメインの DNS レコードを取得する


- **使用方法**:

```sh
x gddy domain record ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | DNS レコードを取得するドメイン |


### x gddy domain record edit

指定したタイプと名前で指定したドメインを編集する


- **使用方法**:

```sh
x gddy domain record edit <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | DNS レコードを編集するドメイン |


### x gddy domain record rm

指定したタイプと名前で指定したドメインのすべての DNS レコードを削除する


- **使用方法**:

```sh
x gddy domain record rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | DNS レコードを削除するドメイン |
