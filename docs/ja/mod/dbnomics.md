---
url: /ja/mod/dbnomics.md
---
# x dbnomics

DBnomics は世界有数の経済データ集積プラットフォームで、IMF、世銀、ECB などの無料データを提供しています。

本モジュールは DBnomics Web API (v22) に対する x-cmd の軽量な CLI ラッパーです。


::: tip 認証は不要です。すべての API リクエストは x ccmd により 1 時間キャッシュされます。
ドキュメント: https://api.db.nomics.world/v22
:::

::: tip 推奨される探索手順:
1. x dbnomics alias — 定義済みエイリアスを確認 (us.cpi、bis.eur など)
2. x dbnomics search &lt;keyword&gt; — データセットの全文検索
3. x dbnomics provider — データ提供元を一覧
4. x dbnomics dataset &lt;provider&gt; — 特定のデータセットを閲覧
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — シリーズを一覧表示
:::

::: tip 完全なシリーズ ID の見つけ方:
1. x dbnomics provider — provider_code を特定 (例: IMF、BIS)
2. x dbnomics dataset &lt;provider&gt; — dataset_code を特定 (例: WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — series_code を特定

完全な ID の形式: provider_code/dataset_code/series_code
:::

::: tip
data サブコマンドは単一シリーズのみ対応します。複数系列の整列出力には align を使ってください。
:::

::: tip IMF WEO の単位について: persons = 百万、us_dollars = 十億、pcent_change = パーセント変化。
DBnomics API は桁数情報を提供しないため、各データソースの公式ドキュメントを参照してください。
:::

::: tip IMF WEO の動的エイリアス — imf.&lt;cc&gt;.&lt;suffix&gt;
例: imf.th.gdp (タイの GDP)、imf.kr.cpi (韓国の CPI)、imf.cn.gdp.growth (中国の GDP 成長率)

国コード: x dbnomics code region2

指標サフィックス: x dbnomics code weoseries
:::

::: tip IMF WEO 経済グループの動的エイリアス — imf.&lt;group&gt;.&lt;suffix&gt;
例: imf.eu.gdp (EU の GDP)、imf.g7.gdp.growth (G7 の成長率)、imf.asean.ppp (ASEAN の PPP)

グループ: eu (EU)、euro (ユーロ圏)、g7、asean、world、advanced、emerging、latam、mideast、devasia、africa、deveur

全リスト: x dbnomics code weoagg
:::

::: tip BIS 為替レートの動的エイリアス — bis.&lt;currency&gt; (月次、USD 建て)
例: bis.eur (ユーロ)、bis.cny (CNY)、bis.jpy (JPY)

通貨コード: x dbnomics code currency
:::

::: tip BIS 政策金利の動的エイリアス — bis.rate.&lt;cc&gt; (月次政策金利)
例: bis.rate.us (Fed)、bis.rate.eu (ECB)、bis.rate.jp (BOJ)

国コード: x dbnomics code cbpol
:::

::: tip 定義済みエイリアス (bls.cpi、fed.10y、wb.gold など) は x dbnomics alias が管理します。
/ を含まない ID は、まず動的パターン、次に定義済みエイリアス表と照合されます。
:::

::: tip gov.* 指標は絶対値と比率を区別します: gov.revenue は自国通貨、gov.revenue.gdp は GDP に占める %。
ppp.share はその国の世界 GDP に占める割合（PPP ベース）です。
:::


## 使用例

中国の GDP 成長率を取得 (IMF WEO 年次)

```sh
x dbnomics data imf.cn.gdp.growth
```

米国 Purchasing Power Parity ベース GDP を取得

```sh
x dbnomics data imf.us.ppp
```

米国政府債務を取得 (GDP 比 %)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

米国政府歳入を取得 (GDP 比 %)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

米国コアインフレ率を取得 (食品・エネルギーを除く)

```sh
x dbnomics data imf.us.core.inflation
```

米国産出ギャップを取得 (潜在 GDP 比 %)

```sh
x dbnomics data imf.us.output.gap
```

日本の雇用を取得 (百万)

```sh
x dbnomics data imf.jp.employment
```

韓国の国民貯蓄率を取得 (GDP 比 %)

```sh
x dbnomics data imf.kr.savings
```

ドイツ経常収支黒字を取得 (GDP 比 %)

```sh
x dbnomics data imf.de.ca
```

中国の世界 GDP シェアを取得 (PPP ベース)

```sh
x dbnomics data imf.cn.ppp.share
```

米国 GDP デフレーターを取得

```sh
x dbnomics data imf.us.gdp.deflator
```

日本政府純債務を取得 (GDP 比 %)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

EU の GDP 成長率を取得

```sh
x dbnomics data imf.eu.gdp.growth
```

G7 のインフレ率を取得

```sh
x dbnomics data imf.g7.inflation
```

米国 CPI を取得 (BLS 月次)

```sh
x dbnomics data bls.cpi
```

EUR/USD 為替レートを取得

```sh
x dbnomics data bis.eur
```

FRB の政策金利を取得

```sh
x dbnomics data bis.rate.us
```

金価格を取得 (WB 年次)

```sh
x dbnomics data wb.gold
```

米国/ドイツ/日本の CPI を比較 (IMF WEO 年次)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

米国の財政収入・支出・純貸出を比較 (GDP 比 %)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

米国債の利回り曲線を比較

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

中国/米国/日本の PPP ベース GDP を比較

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

定義済みエイリアスをすべて一覧表示

```sh
x dbnomics alias
```

IMF WEO 指標サフィックスをすべて一覧表示

```sh
x dbnomics code weoseries
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x dbnomics provider](/ja/mod/dbnomics/provider.md) | データ提供元を照会する |
| [x dbnomics dataset](/ja/mod/dbnomics/dataset.md) | データセットを照会する |
| [x dbnomics series](/ja/mod/dbnomics/series.md) | 時系列を照会する |
| [x dbnomics search](/ja/mod/dbnomics/search.md) | データセットの全文検索 |
| [x dbnomics lastupdate](/ja/mod/dbnomics/lastupdate.md) | 最近更新されたデータセットと提供元を一覧表示 |
| [x dbnomics index](/ja/mod/dbnomics/index.md) | ローカルデータセットインデックスの生成と照会 |
| [x dbnomics alias](/ja/mod/dbnomics/alias.md) | 定義済みインジケーターのエイリアス表を表示 |
| [x dbnomics data](/ja/mod/dbnomics/data.md) | 単一系列の観測値を直接取得 |
| [x dbnomics align](/ja/mod/dbnomics/align.md) | 複数の系列を統一した時間軸に揃える |
| [x dbnomics code](/ja/mod/dbnomics/code.md) | 動的エイリアス構築用のコード参照表を表示。詳細: x dbnomics code --help |
