---
url: /ja/mod/gcal/cur.md
---
# x gcal cur

現在のセッションの既定値の管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gcal cur set](#x-gcal-cur-set) | 国コードやカレンダー形式を含め、現在セッションの既定値を設定する |


### x gcal cur set

国コードやカレンダー形式を含め、現在セッションの既定値を設定する


- **使用方法**:

```sh
x gcal cur|--cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gcal cur set cc=](#x-gcal-cur-set-cc) | 祝日カレンダーの既定の国コード |
| [x gcal cur set type=](#x-gcal-cur-set-type) | カレンダー形式の種類 |


### x gcal cur set cc=

祝日カレンダーの既定の国コード


- **使用方法**:

```sh
x gcal cur|--cur set cc=
```

### x gcal cur set type=

カレンダー形式の種類


- **使用方法**:

```sh
x gcal cur|--cur set type=
```