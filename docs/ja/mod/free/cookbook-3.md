---
url: /ja/mod/free/cookbook-3.md
---

# Linux メモリモデルと x free の読み解き

## Linux メモリ統計の真実

Linux カーネルは**機会主義的キャッシュ**方式を採用しています。空きメモリがあればファイルデータのキャッシュに使い、アプリケーションがメモリを必要とすればキャッシュは即座に解放されます。

`x free` は `/proc/meminfo` を読み取ってメモリの概況を表示します：

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## 各フィールドの意味

| フィールド | 出典 | 説明 |
|-----------|------|------|
| **total** | MemTotal | 物理メモリの総量 |
| **used** | MemTotal - MemFree | 使用中のメモリ（キャッシュを含む） |
| **free** | MemFree | 完全に空いているメモリ |
| **shared** | Shmem | 共有メモリ（tmpfs など） |
| **buff/cache** | Buffers + Cached | ファイルキャッシュとバッファ |
| **available** | MemAvailable | カーネルが見積もった利用可能メモリ |

**重要なポイント**：`used` が大きくてもメモリが不足しているとは限りません。`buff/cache` はいつでも回収できるからです。

## 恒等式

```
total = used + free
used  = アプリケーション + カーネルデータ + buff/cache
available ≈ free + 回収可能な buff/cache
```

`available` はカーネルの見積もった値であり、通常は `free + buff/cache` より小さくなります。キャッシュの一部がアクティブなファイルページで、すぐには捨てられないためです。

## macOS 版との違い

macOS 版は複雑なメモリ圧縮を扱うために **Detail/vm_stat の二層ビュー**を使いますが、Linux 版は**一層の標準形式**を維持します：

- Linux にはメモリ圧縮の仕組みがない（compressed カラムも無い）
- Linux の `buff/cache` は macOS の `cache + purgeable` に相当する
- Linux は標準の `free` コマンド形式を使うので、移行が容易

## 色分け

| 要素 | 色 | 意味 |
|------|----|------|
| **Mem:/Swap:** ラベル | シアン | メモリの識別子 |
| **used** | 使用率に応じて変化 | >80% は赤、50-80% は黄、<50% は緑 |
| **free/available** | 可用性に応じて変化 | 十分なときは緑、余裕がなくなると赤 |
| **buff/cache** | 緑 | 回収可能なキャッシュ |

色は絶対的な回収可能性ではなく、メモリ圧迫の程度を示します。

## 心配すべき状況

| 状況 | 判断基準 | 対処 |
|------|---------|------|
| 🟢 **正常** | `available` > total の 20% | 対応は不要 |
| 🟡 **注意** | `available` < total の 10% | 推移を注視する |
| 🔴 **危険** | `available` < total の 5% | アプリを閉じるか、メモリを追加する |

**Swap の使用量**：少し使うのは正常で、80% を超えるとメモリ不足が深刻になります。
