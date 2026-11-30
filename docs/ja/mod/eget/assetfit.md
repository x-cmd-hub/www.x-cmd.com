---
url: /ja/mod/eget/assetfit.md
---
# x eget assetfit

アセット単位の表示 — 各アセットに fit ラベルを付与する


::: tip アセットごとに 1 行。fit ラベルは単一（`+` で連結した複数ラベルではありません）。
ラベルは 3 つの形式:
  - `platform/<os>/<arch>` — 単一プラットフォーム（例: `platform/darwin/arm64`）
  - `platform/<os>/universal` — 本物の fat/universal バイナリ（名前に `universal` トークンがあるか、両方の arch トークンが含まれる）
  - `runtime/<type>` または `runtime/<type>/<arch>` — パッケージ／インタプリタ形式（rpm/deb/dmg/whl/jar/pex/wasm）

`x eget fit` との関係: fit はスロット単位（スロットごとに 1 アセット）、assetfit はアセット単位（アセットごとに 1 ラベル）。同じリリースでも切り口が異なります。

デフォルトの yml はフラットな配列（tsv と同じフィールド）。`--verbose` を付けると `eget/collectedAt/assets[]` の下にラップされます。

統計ツール向け: アセット単位のカバレッジ — どのプロジェクトがどのランタイムを提供しているか，哪些に universal バイナリがあるかなど。
:::


## 使用例

ripgrep の各アセットに fit（プラットフォームスロット）を付与する

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip は .msi と .tar.xz を提供し、それぞれ platform か runtime でタグ付けされる

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng は .wasm を提供（runtime/wasm としてタグ付け）

```sh
x eget assetfit quickjs-ng/quickjs
```

フラットな yml 配列（tsv と同じフィールド）

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

封入された yml（eget/collectedAt + assets[]）

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## 使用方法

```sh
x eget assetfit [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-t`, `--tag` | リリースのバージョンテッグを指定する |
| `--pre-release` | プレリリース版を許可する（--tag が指定されていない場合のみ） |
| `--verbose` | yml はフラットな配列の代わりに封入形式（eget/collectedAt + assets[]）を使う |
