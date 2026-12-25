---
url: /ja/mod/dbnomics/cookbook-4.md
---

# Codex - 論文向けの IMF WEO データを取得する

経済系の論文を書くときは、チャート用に IMF WEO のデータが必要になることがよくあります。従来は、IMF のサイトでデータセットを探して、アカウントを作り、CSV をダウンロードして、Python や Excel でチャートを描くという手順でした。適切なデータセットを見つけるだけでも数時間かかることがあります。

今は Codex に必要なものを伝えるだけで、`x dbnomics` がそのまま処理します。

## クイックスタート

```bash
x dbnomics で IMF WEO の米国 GDP 成長率データを探してください - 課題論文用の時系列チャートが必要です
```

Codex はエイリアス `imf.us.gdp` を使って IMF WEO の米国 GDP 成長率データを直接探し、学術標準の時系列折れ線チャートを作り、さらに分析するために Stata、R、Python へ取り込める CSV ファイルを出力します。

## FAQ

### Q: IMF WEO の動的エイリアスはどう使う？

形式は `imf.<country code>.<indicator suffix>` です:

- `imf.us.gdp` - 米国の GDP (USD)
- `imf.us.gdp.growth` - 米国 GDP 成長率 (変化率 %)
- `imf.us.gdp.ppp` - 米国 PPP 基準 GDP
- `imf.cn.gdp.growth` - 中国の GDP 成長率

すべての指標サフィックスを調べる: `x dbnomics code weoseries`

よく使う指標サフィックス:
- `gdp` - GDP (USD)
- `gdp.growth` - GDP 成長率 (%)
- `cpi` - CPI
- `inflation` - インフレ率
- `unemployment` - 失業率

### Q: 生成されるチャートは学術基準を満たす？

はい。チャートには軸ラベル、凡例、出典の記載が含まれます。Codex に「課題論文用」と伝えれば、学術標準に従って生成されます。IMF WEO データの単位表記: persons（100 万人）、us_dollars（10 億ドル）、pcent_change（変化率 %）

### Q: どの統計ソフトがデータを取り込める？

CSV ファイルはそのまま以下に取り込めます:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: 直接開ける

### Q: 引用はどう書けばよい？

推奨される引用形式:「Source: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, accessed via DBnomics platform.」Codex が生成するデータファイルには完全な出典情報が含まれます。

### Q: 複数国のデータがパネル分析で必要なときは？

Codex に「2000 年から 2023 年までについて、中国、インド、ブラジル、ロシア、南アフリカの GDP 成長率データがパネル回帰用に必要です」と伝えて、Codex はデータを取得してパネル形式で出力します。
