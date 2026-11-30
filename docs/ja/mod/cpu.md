---
url: /ja/mod/cpu.md
---
# x cpu

CPU ツールには 3 つのモードがあります:
- "x cpu"（デフォルト = sum）: 静的情報 + リアルタイム負荷をまとめて表示
- "x cpu info": 静的ハードウェア情報のみ（モデル、キャッシュ、ARM 機能など）
- "x cpu stat": リアルタイム CPU 負荷のみ（全体 + コアごとの使用率）

エンディアン検出にも対応。統一された出力でクロスプラットフォームに対応。


::: tip
Apple Silicon Mac（M1/M2/M3 など）では、最初の 2 コア（cpu0、cpu1）が効率コア（E-core）、残り 8 コアが性能コア（P-core）です。`x cpu` または `x cpu stat` を実行すると、コアごとのリアルタイム負荷と種類を確認できます。
:::


## 使用例

例: CPU の全体像を表示する (info + stat)

```sh
x cpu
```

例: CPU の静的ハードウェア情報のみを表示する

```sh
x cpu info
```

例: CPU の基本的な情報を表示する

```sh
x cpu info --simple
```

例: リアルタイムの CPU 負荷のみを表示する

```sh
x cpu stat
```

例: システムのエンディアンを検出する

```sh
x cpu endianness
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cpu sum](/ja/mod/cpu/sum.md) | まずすべての静的ハードウェアフィールドを表示し、続いてリアルタイムの CPU 負荷統計を追加します（「x cpu」を単独で実行した場合と同じ） |
| [x cpu info](/ja/mod/cpu/info.md) | CPU の静的ハードウェア情報のみを表示します（負荷統計は含みません）。 |
| [x cpu stat](/ja/mod/cpu/stat.md) | リアルタイムの CPU 負荷統計のみを表示します（ハードウェア情報は含みません）。 |
| [x cpu endianness](/ja/mod/cpu/endianness.md) | システムのエンディアン（バイト順）を検出します（l = リトルエンディアン、b = ビッグエンディアン） |
