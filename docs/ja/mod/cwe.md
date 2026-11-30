---
url: /ja/mod/cwe.md
---
# x cwe

x-cmd を裏で動かす CWE コマンドラインインターフェースは、curl 経由で MITRE CWE カタログを取得します。


::: tip
- API キーは不要です。データは公開の MITRE CWE カタログから直接取得します。
- 初回の呼び出しで `2000.csv.zip`（約 640 KB）をダウンロードし、ローカルにキャッシュします。
- キャッシュされたカタログはめったに 바뀌지 않습니다（TTL 30 日）。`x cwe update` で強制的に更新できます。
- カタログは非常に大きい（969 件以上）ため、対話的な閲覧には `x cwe fz`、スクリプト処理には `x cwe ls --tsv | grep <pattern>` を使います。
- 完全なレコード（説明、関連する脆弱性、緩和策、影響、観測された例）を得るには `x cwe info CWE-NNN` を使います。
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cwe info](/ja/mod/cwe/info.md) | ID で 1 件以上の CWE レコードを検索する（完全な説明、関連する脆弱性、緩和策、影響など） |
| [x cwe ls](/ja/mod/cwe/ls.md) | キャッシュ済みのすべての CWE 行をストリーミング表示します。TTY → fzf ピッカー、パイプ → TSV。キャッシュが古い（30 日超）場合は自動的に更新します。 |
| [x cwe fz](/ja/mod/cwe/fz.md) | キャッシュ済みのすべての CWE に対する対話的な fzf ピッカー |
| [x cwe update](/ja/mod/cwe/update.md) | MITRE からローカルの CWE キャッシュを更新する |
| [x cwe data](/ja/mod/cwe/data.md) | ローカルの CWE キャッシュを管理し、場所・状態・ベース URL を照会する |
| [x cwe --](/ja/mod/cwe/--.md) | `x cwe info` のショートカット — 引数を素の CWE ID として扱う |
