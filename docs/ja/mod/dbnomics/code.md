---
url: /ja/mod/dbnomics/code.md
---
# x dbnomics code

動的エイリアス構築用のコード参照表を表示。詳細: x dbnomics code --help

## 使用例

国コード（2文字 → IMF WEO 3文字、imf.&lt;cc&gt;.* エイリアス用）

```sh
x dbnomics code region2
```

IMF WEO 指標サフィックス（imf.*.&lt;suffix&gt; エイリアス用）

```sh
x dbnomics code weoseries
```

通貨コード（ISO 4217 → BIS ペア、bis.&lt;currency&gt; エイリアス用）

```sh
x dbnomics code currency
```

中央銀行金利の国コード（bis.rate.&lt;cc&gt; エイリアス用）

```sh
x dbnomics code cbpol
```

経済グループコード（imf.&lt;group&gt;.* エイリアス用、例: eu、g7、asean）

```sh
x dbnomics code weoagg
```

## 使用方法

```sh
x dbnomics code <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コード表名 (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
