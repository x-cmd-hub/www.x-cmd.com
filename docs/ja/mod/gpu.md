---
url: /ja/mod/gpu.md
---
# x gpu

3つのモード（sum/info/stat）を備えた GPU ツール。クロスプラットフォームで統一された出力形式


::: tip
状態をまとめて見たい？ `x gpu` は info（ハードウェア性能）と stat（リアルタイム負荷）を統合表示します
:::

::: tip
スクリプトで統計を収集しますか？ `x gpu stat` はリアルタイムの利用率/メモリのみを出力するため、パイプ処理に適しています
:::

::: tip
Metal の対応機能、ディスプレイ、リフレッシュレートが知りたい？ `x gpu info` は利用率を含みません
:::

::: tip
macOS では info は既定で 1 日キャッシュされます。`--fresh` を付けると system_profiler/ioreg を再実行します
:::

::: tip
基本的な情報だけで十分？ `x gpu info --simple` は Metal API と IOKit の追加フィールドを省略します
:::


## 使用例

例: GPU の完全な概要を表示する（info + stat）

```sh
x gpu
```

例: GPU の静的ハードウェア情報のみを表示する

```sh
x gpu info
```

例: 基本的な GPU 情報を表示する

```sh
x gpu info --simple
```

例: キャッシュを強制的に更新し、GPU 情報を再取得する

```sh
x gpu info --fresh
```

例: リアルタイムの GPU 利用率のみを表示する

```sh
x gpu stat
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gpu sum](/ja/mod/gpu/sum.md) | "x gpu info" と "x gpu stat" を 1 つの出力にまとめます（"x gpu" を直接実行するのと同じ） |
| [x gpu info](/ja/mod/gpu/info.md) | GPU の静的ハードウェア情報のみを表示（利用率の統計は含みません） |
| [x gpu stat](/ja/mod/gpu/stat.md) | リアルタイムの GPU 利用率とメモリ使用量のみを表示（ハードウェア情報は含みません） |
