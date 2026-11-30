---
url: /ja/mod/dbnomics/cookbook-2.md
---

# x dbnomics: データ探しと整形を 1 つのコマンドにまとめる

アメリカのインフレが本当に落ち着いているのか、労働市場が弱くなっているのかを確かめたい。データとして必要なのは 4 つ。CPI、失業率、求人件数、10 年国債の利回り。

4 つのデータが、4 つの別々のサイト、4 つの別々の形式で並んでいます。月次のものもあれば年次のものもあり、最終的には Excel で VLOOKUP を使いこね回して、すべてを同じタイムラインにそろえることになります。データ準備だけで 30 分以上かかります。

x dbnomics は 1 つの `align` コマンドでこれを解決します。一度にすべてを取得してタイムラインを自動でそろえ、頻度の違うデータの欠損値も埋めてくれます。従来 40 分かかっていたデータ整形が 30 秒で終わります。

## クイックスタート

```bash
# 1 つの指標を取得する
x dbnomics data bls.cpi --csv

# 複数の指標のタイムラインをそろえる
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# ファイルに書き出す
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## FAQ

### Q: `align` と `data` の違いは？

`data` は 1 本の系列を取得します。`align` は複数の系列を同時に取得し、タイムラインを自動でそろえます。データソースの時間粒度（月次、四半期、年次）が異なる場合、サーバー側が自動で統一して欠損値も埋めます。比較分析には `align` を使ってください。

### Q: サイトごとに頻度が違っていたらどうする？

`align` が自動で処理します。例えば BLS の CPI は月次、WB の金価格は年次ですが、そろえたあとはすべて月次に統一され、年次データがない月は null で埋まります。

### Q: すぐ使えるエイリアスは？

インフレ (`bls.cpi`, `imf.us.inflation`)、成長 (`imf.cn.gdp.growth`)、雇用 (`bls.unemployment`, `bls.payrolls`)、金利 (`fed.10y`, `bis.rate.us`)、為替 (`bis.eur`, `bis.cny`)、商品 (`wb.gold`, `wb.oil`)、財政 (`imf.us.gov.debt.gdp`)。全リストは `x dbnomics alias` で確認できます。

### Q: スケジュール実行はできる？

できます。`align` コマンドを crontab に書いて定期的に実行し、結果を固定のパスに書き出し、Excel や Python のスクリプトと組み合わせてグラフを自動生成できます。

### Q: 必要なデータはどうやって見つける？

`x dbnomics search "GDP"` で全文検索 → `x dbnomics dataset ECB` でデータセットを閲覧 → `x dbnomics series ECB MIR` で特定の系列を確認 → 使える ID が決まったらスクリプトに追加します。
