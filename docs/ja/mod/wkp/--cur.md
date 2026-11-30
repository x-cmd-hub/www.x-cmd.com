---
url: /ja/mod/wkp/--cur.md
---
# x wkp --cur

現在のセッションのデフォルト値の管理


::: info
- endpoint: エンドポイントを設定する（非必須）
- proxy: API リクエストのネットワークプロキシを設定する
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x wkp --cur set](#x-wkp-cur-set) | Wikipedia の設定を行う |


### x wkp --cur set

Wikipedia の設定を行う


- **使用方法**:

```sh
x wkp --cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x wkp --cur set proxy=](#x-wkp-cur-set-proxy) | プロキシ設定 |
| [x wkp --cur set endpoint=](#x-wkp-cur-set-endpoint) | API エンドポイント（非必須） |


### x wkp --cur set proxy=

プロキシ設定


- **使用方法**:

```sh
x wkp --cur set proxy=
```

### x wkp --cur set endpoint=

API エンドポイント（非必須）


- **使用方法**:

```sh
x wkp --cur set endpoint=
```