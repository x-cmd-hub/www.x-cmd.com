---
url: /ja/mod/bwh/migrate.md
---
# x bwh migrate

VPS を別の場所へ移行します。

## 使用例

VPS を USCA_2 データセンター（カリフォルニア州ロサンゼルス）へ移行します。

```sh
x bwh migrate start USCA_2
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh migrate start](#x-bwh-migrate-start) | VPS の移行を新しい場所へ開始する。 |
| [x bwh migrate available](#x-bwh-migrate-available) | 利用可能なすべての移行先を返す。 |


### x bwh migrate start

VPS の移行を新しい場所へ開始する。


- **使用方法**:

```sh
x bwh migrate start
```

### x bwh migrate available

利用可能なすべての移行先を返す。


- **使用方法**:

```sh
x bwh migrate available
```