---
url: /ja/mod/mac/alias.md
---
# x mac alias

`x mac` コマンドのエイリアスを設定する

## 使用例

エイリアス機能を有効にして mcli に設定し、以後 mcli を x mac の代わりに使う

```sh
x mac alias enable mcli
```

エイリアス機能を有効にする。パラメータを指定しない場合はデフォルトで m となり、以後 m を x mac の代わりに使える

```sh
x mac alias enable
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | `x mac` コマンドの現在のエイリアス状態を確認する |
| [x mac alias enable](#x-mac-alias-enable) | `x mac` コマンドのエイリアスを設定して有効にする |
| [x mac alias disable](#x-mac-alias-disable) | 設定したエイリアスを無効にする |


### x mac alias status

`x mac` コマンドの現在のエイリアス状態を確認する


- **使用方法**:

```sh
x mac alias status
```

### x mac alias enable

`x mac` コマンドのエイリアスを設定して有効にする


- **使用方法**:

```sh
x mac alias enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | エイリアス |


### x mac alias disable

設定したエイリアスを無効にする


- **使用方法**:

```sh
x mac alias disable
```