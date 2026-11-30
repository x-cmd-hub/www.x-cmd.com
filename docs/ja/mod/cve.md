---
url: /ja/mod/cve.md
---
# x cve

x-cmd を基盤とする CVE コマンドラインインターフェースが、curl 経由で x-cmd/cve から CVE インデックスを取得します。


::: tip x cve                          # キャッシュされたすべての CVE を一覧 / fzf で選ぶ（新しい順）
- **実際に使うのはこの 4 個のコマンドです：**
  ```sh
  x cve info CVE-2024-0001       # id で検索（または `x cve 2024-0001`）
  x cve detail CVE-2024-0001     # 完全な上流レコードを取得（影響範囲、CWE、参照、ADP）
  x shodan cve CVE-2024-0001     # Shodan で補強：EPSS、KEV、exploit、ベンダーの advisory
  ```

  &lt;https://x-cmd.com/mod/cve&gt; と &lt;https://x-cmd.com/mod/shodan/cve&gt; を参照してください。
- API キー不要、sudo  不要、バックグラウンドサービス不要です。`x cve` は軽量な shell モジュールで、年ごとに xz 圧縮した TSV を `github.com/x-cmd/cve/releases/download/data/` で毎日公開しています。
- **「悪用可能か，谁が影響を受けるか，パッチは何か」を知りたいときは `x shodan cve` にひと手間かける価値があります**。Shodan は上流の CVE レコード自体には含まれない EPSS、KEV 一覧、exploit の解説、ベンダーの advisory をまとめて汛щает。
- 2 回目以降はキャッシュヒット：当年は 1 日ごとに更新され、往年分は 180 日キャッシュされます。
- 短縮形：`x cve 2026` は `x cve year --tsv 2026`、`x cve 2026-9999` は `x cve info CVE-2026-9999`、`x cve 2026-05` は `x cve year 2026 | grep CVE-2026-05` です。
- 完全な上流レコード（影響を受ける製品、CWE、参照、タイムライン、ADP）は `x cve detail CVE-YYYY-NNNN` を使ってください。
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cve info](/ja/mod/cve/info.md) | id で 1 件以上の CVE レコードを検索（年ごとの軽量キャッシュ、快速フィールドのみ） |
| [x cve detail](/ja/mod/cve/detail.md) | CVEProject/cvelistV5 から完全な上流レコードを取得（影響を受ける製品、CWE、参照、メトリクス、タイムライン、ADP） |
| [x cve year](/ja/mod/cve/year.md) | 指定年に公開された CVE を閲覧する |
| [x cve recent](/ja/mod/cve/recent.md) | 直近に公開された CVE を表示する |
| [x cve ls](/ja/mod/cve/ls.md) | キャッシュされた CVE の全行をストリーム出力します。TTY なら fzf 選択、パイプなら TSV になります。今年と去年のファイルが古い場合（1時間超）は自動的に更新します。 |
| [x cve fz](/ja/mod/cve/fz.md) | キャッシュされたすべての CVE に対する対話型 fzf 選択 |
| [x cve update](/ja/mod/cve/update.md) | ローカルの CVE キャッシュを更新（マニフェストと全年のファイル） |
| [x cve data](/ja/mod/cve/data.md) | ローカルの CVE キャッシュを管理し、その場所・状態・ベース URL を照会する |
| [x cve repo](/ja/mod/cve/repo.md) | CVEProject/cvelistV5 の完全なローカルクローンを管理（旧方式） |
| [x cve --](/ja/mod/cve/--.md) | `x cve info` の短縮形 — 引数だけをそのまま CVE id として扱う |
