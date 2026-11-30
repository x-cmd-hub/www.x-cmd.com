---
url: /ja/mod/coincap/--cfg.md
---
# x coincap --cfg

apikey などの設定項目を管理する


::: info
- apikey: CoinCap の API キーを設定する
- proxy: API リクエスト用のネットワークプロキシを設定する
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | 設定項目を出力する |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | apikey |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | プロキシを設定 |
| [x coincap --cfg set](#x-coincap-cfg-set) | CoinCap の設定を行う |


### x coincap --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

apikey


- **使用方法**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

プロキシを設定


- **使用方法**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

CoinCap の設定を行う


- **使用方法**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | プロキシ設定 |


### x coincap --cfg set apikey=

apikey


- **使用方法**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

プロキシ設定


- **使用方法**:

```sh
x coincap --cfg set proxy=
```