---
url: /ja/mod/dbnomics/align.md
---
# x dbnomics align

複数の系列を統一した時間軸に揃える


::: tip
形式フラグがない場合、対話端末では csv app が開き、パイプやリダイレクトでは TSV を出力します。
:::

::: tip
内部では JSON API (align_periods=1) を使って厳密に揃え、欠損値は null で補完します。
:::

::: tip
同じ provider・同じ-frequency の系列はまとめて揃えると、null が多くなりません。
:::

::: tip
エイリアスと完全 ID の検索方法は x dbnomics --help を参照
:::


## 使用例

米国/ドイツ/日本の CPI を比較。対話端末では csv app を開き、パイプ時は TSV を出力

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

CSV 形式: 米国/中国の GDP を比較。データベース取り込み、表計算、スクリプト処理に最適

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

TSV 形式: 米国国債利回り曲線を比較。awk/grep とのパイプ処理に便利

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

JSON 形式: 米国/中国/ドイツの CPI を比較。完全な API レスポンスでプログラム処理向け

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

米国 CPI と PPI を比較（BLS 月次）

```sh
x dbnomics align bls.cpi bls.ppi
```

中国/ドイツ/日本の GDP 増加率を比較（IMF 年次）

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

中国/インド/ベトナムの GDP 増加率を比較（新興アジア）

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

米国政府の歳入と歳出を比較（% GDP）

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

米国/日本/德国的政府債務を比較（% GDP）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

米国/中国/インドの PPP GDP を比較

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

米国/シンガポール/韓国の1人当たりPPP GDPを比較

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

Fed/ECB/BOJ の政策金利を比較

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

米国/ドイツ/フランスの失業率を比較

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

米国/日本/德国的国民貯蓄率を比較（% GDP）

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

米国とドイツのコアインフレを比較

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

米国/ドイツ/日本の経常収支を比較（% GDP）

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

米国/中国/インドの世界GDPシェアを比較（PPP）

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

米国の政府総債務と純債務を比較（GDP比）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

米国の財輸出と輸入の伸びを比較

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

EUR/CNY/JPY 為替トレンドを比較

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

金/原油/銅価格のトレンドを比較

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

EU/米国/ASEAN のGDP成長を比較

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

先進国と新興国のインフレを比較

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

EU/米国/ユーロ地域の失業率を比較

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

フィ和政府線：米国インフレと失業率

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

オクンの法則：米国GDP成長と失業率

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

BRICS成長：中国/ブラジル/インド/ロシアのGDP成長

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

ベバリッジ曲線：米国失業率と求人数

```sh
x dbnomics align bls.unemployment bls.jolts
```

財政の持続可能性：米国の債務・歳入・歳出（GDP比）

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

主权債務：イタリア/ギリシャ/スペイン/ドイツの政府債務（GDP比）

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

S-Iバランス：美国的貯蓄と投資（GDP比）

```sh
x dbnomics align imf.us.savings imf.us.investment
```

貿易の動態：米国輸出と輸入の伸び

```sh
x dbnomics align imf.us.exports imf.us.imports
```

輸出競争力：ドイツ/中国/日本の輸出増速

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

投資主導成長：韓国のGDP成長と投資率

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

期間プレミアム：米国10年債と30年債のスプレッド

```sh
x dbnomics align fed.10y fed.30y
```

世界経済の構図：中国/米国/EU/日本の世界GDPシェア（IMF PPP）

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

北大西洋労働市場：米国/英国/フランスの失業率

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

グローバル不均衡：美国/中国/ドイツ/日本の経常収支

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

貴金属：金と銀の価格のトレンド

```sh
x dbnomics align wb.gold wb.silver
```

商品サイクル：原油と銅の価格（景気循環の受注指標）

```sh
x dbnomics align wb.oil wb.copper
```

米国 vs 世界：米国と世界のGDP成長

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

新興国インフレ：中南米/中東/アフリカ

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

支出面GDP：ドイツの消費/投資/輸出/輸入をCSVで表計算ソフト用に（Eurostat年次）

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

生産面GDP：德国的付加価値（業種別）をCSVで表計算ソフト用に（農業/産業/建設業/サービス業、Eurostat年次）

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

支出面GDP：米国GDPと消費をCSVで表計算ソフト用に（OECD年次、USD）

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

支出面GDP：中国GDPと消費をCSVで表計算ソフト用に（OECD年次、CNY）

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

支出面GDP：中国の消費/投資/輸出/輸入のGDP比をCSVで（UNCTAD年次）

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

支出面GDP：日本の消費/投資/輸出/輸入のGDP比をCSVで（UNCTAD年次）

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

支出面GDP：欧州の消費/投資/輸出/輸入のGDP比をCSVで（UNCTAD年次）

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

支出面GDP：米国の消費/投資/輸出/輸入のGDP比をCSVで（UNCTAD年次）

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

生産面GDP：中国の鉱業/サービス/農業/その他のGDP比をCSVで（UNCTAD年次、合計=100%）

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

生産面GDP：フランスの製造業/サービス/農業/その他のGDP比をCSVで（UNCTAD年次、合計=100%）

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

生産面GDP：米国の製造業/サービス/農業/その他のGDP比をCSVで（UNCTAD年次、合計=100%）

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

生産面GDP：日本の製造業/サービス/農業/その他のGDP比をCSVで（UNCTAD年次、合計=100%）

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

生産面GDP：ドイツの製造業/サービス/農業/その他のGDP比をCSVで（UNCTAD年次、合計=100%）

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## 使用方法

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 1つ目の系列IDまたはエイリアス |
| `#2` | 2つ目の系列IDまたはエイリアス |
| `#n` | 追加の系列IDまたはエイリアス（同一プロバイダー・同一周波数を推奨） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | CSV形式で出力（デフォルト） |
| `--tsv` | TSV形式で出力 |
| `--json` | JSON形式で出力 |
| `--raw` | APIの生のJSONレスポンス |
| `--limit` | 返す観測値の件数 |
| `--offset` | スキップする観測値の件数 |
