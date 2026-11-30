---
url: /ja/mod/dbnomics/data.md
---
# x dbnomics data

単一系列の観測値を直接取得


::: tip
単一シリーズのみ対応。複数の系列には align を使用してください。
:::

::: tip
書式フラグがない場合、対話型ターミナルでは csv app が開き、パイプやリダイレクトでは TSV を出力します。
:::

::: tip
エイリアス: / のない ID はまず動的パターンに、次にエイリアス表で照合されます。x dbnomics --help を参照
:::


## 使用例

中国の GDP 成長率を取得します。対話型ターミナルでは csv app が開き、パイプ時は TSV を出力します

```sh
x dbnomics data imf.cn.gdp.growth
```

CSV 形式: 米国 GDP。データベース取り込み、表計算ソフト、スクリプト処理に適した形式です

```sh
x dbnomics data --csv imf.us.gdp
```

TSV 形式: タイの GDP 成長率。awk/grep と組み合わせたパイプ処理に適しています

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

JSON 形式: インドの1人当たり GDP。プログラム処理に適したAPIの完全なレスポンスです

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] 韓国の失業率

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] 日本のインフレ率

```sh
x dbnomics data imf.jp.inflation
```

[IMF] 米国コアインフレ率（食品・エネルギーを除く）

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] 米国の産出ギャップ

```sh
x dbnomics data imf.us.output.gap
```

[IMF] 米国政府債務（GDP比）

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] 日本政府収入（GDP比）

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] ドイツ政府支出（GDP比）

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] 米国政府純借贷（GDP比）

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] 米国雇用者数（百万人）

```sh
x dbnomics data imf.us.employment
```

[IMF] 中国の人口（百万）

```sh
x dbnomics data imf.cn.population
```

[IMF] 日本の国民貯蓄率（% GDP）

```sh
x dbnomics data imf.jp.savings
```

[IMF] 韓国の投資率（% GDP）

```sh
x dbnomics data imf.kr.investment
```

[IMF] 德国的经常收支余额（% GDP）

```sh
x dbnomics data imf.de.ca
```

[IMF] 米国輸出増加率

```sh
x dbnomics data imf.us.exports
```

[IMF] 中国輸入増加率

```sh
x dbnomics data imf.cn.imports
```

[IMF] 米国商品輸出増加率

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] 米国 GDP デフレーター

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] 中国の世界GDPに占める割合（PPP）

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] 米国実質1人当たりPPP GDP（2017年国際ドル）

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] 米国政府純債務（% GDP）

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] 米国政府財政収支（% GDP）

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] 米国コア CPI 指数水準

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] EUR/USD 為替レート

```sh
x dbnomics data bis.eur
```

[BIS FX] CNY/USD 為替レート

```sh
x dbnomics data bis.cny
```

[BIS Rate] 米国 Fed 政策金利

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] ECB 政策金利

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] 日銀 政策金利

```sh
x dbnomics data bis.rate.jp
```

[BLS] 米国 CPI（月次）

```sh
x dbnomics data bls.cpi
```

[BLS] 米国失業率（月次）

```sh
x dbnomics data bls.unemployment
```

[BLS] 米国非農業雇用者数（月次）

```sh
x dbnomics data bls.payrolls
```

[FED] 米国10年国債利回り

```sh
x dbnomics data fed.10y
```

[FED] 米国2年国債利回り

```sh
x dbnomics data fed.2y
```

[WB] 金価格（年次）

```sh
x dbnomics data wb.gold
```

[WB] 原油価格（年次）

```sh
x dbnomics data wb.oil
```

[WB] 銅価格（年次）

```sh
x dbnomics data wb.copper
```

[完全ID] 韓国の GDP

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## 使用方法

```sh
x dbnomics data [FLAGS] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | シリーズ ID またはエイリアス（単一シリーズのみ） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | CSV 形式で出力 |
| `--tsv` | TSV 形式で出力 |
| `--json` | JSON 形式で出力 |
| `--raw` | API の生の JSON レスポンス |
| `--limit` | 返す観測値の個数 |
| `--offset` | スキップする観測値の個数 |
