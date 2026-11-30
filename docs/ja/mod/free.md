---
url: /ja/mod/free.md
---
# x free

メモリの概要と使用メモリ上位10プロセスを表示（デフォルトはスマートグルーピング）。Linux は PSS により共有メモリの二重計上を回避、macOS は footprint により正確なメモリ使用量を取得


::: tip 【Linux メモリモデル】
基本式:

  total = used + free + buff/cache



各列の意味:

  total     : 物理メモリ合計

  used      : 使用済みメモリ (= total - free - buff/cache)

  free      : 完全な空きメモリ

  shared    : tmpfs / shm 共有メモリ (buff/cache の部分集合、通常は回収不可)

  buff/cache: ファイルキャッシュページ (回収可能だが、shared 部分は通常回収不可)

  available : 推定利用可能メモリ (≈ free + 回収可能キャッシュ、カーネルが自動計算)
:::

::: tip 【macOS メモリモデル】
Detail 層のフィールド：

  hardware   : ハードウェア予約 (= hw.memsize - hw.memsize_usable)

  wired      : カーネル予約 (= Pages wired down)、スワップ/圧縮不可

  compressed : 圧縮済みデータ (= Pages occupied by compressor)

  app        : アプリのワーキングセット (= Anonymous - purgeable)

  purgeable  : 回収可能キャッシュ (= Pages purgeable)

  cache      : ファイルキャッシュ (= File-backed pages)

  available  : 空きメモリ (= Pages free + throttled、speculative は含まない)



重要な恒等式（Detail 層 = vm_stat 層）：

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【関連ツール】プロセス単位の分析: x btop, x btm, x ps；生データ: m mem, vm_stat
:::


## 使用例

メモリ使用状況を表示（人間向けフォーマット）

```sh
x free
```

CSV 形式で出力（1 行にまとめ、処理向け）

```sh
x free --csv
```

TSV 形式で出力（ヘッダーなし）

```sh
x free --tsv --no-header
```

2 秒ごとに更新

```sh
x free -s 2
```

毎秒更新、合計 10 回

```sh
x free -s 1 -c 10
```

メモリの概要 + 使用メモリ上位 5 プロセスを表示

```sh
x free --top 5
```

グループ化なし、各プロセスを個別に表示

```sh
x free --group none
```

プロセス名でグループ化

```sh
x free --group cmd
```

すべてのプロセスを表示（件数制限なし）

```sh
x free --top all
```

chrome に一致するプロセスのみ表示

```sh
x free --filter chrome
```

複数のキーワードに一致、すべて表示

```sh
x free --filter "chrome|node" --top all
```

精密モード、マルチプロセスグループのプロセス横断メモリ重複排除（macOS、遅いが正確）

```sh
x free --precise
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x free run](/ja/mod/free/run.md) | メモリ使用状況を表示 |
| [x free top](/ja/mod/free/top.md) | メモリ使用量上位のプロセスを表示（--top と同等） |
