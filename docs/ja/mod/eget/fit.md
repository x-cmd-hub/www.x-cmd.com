---
url: /ja/mod/eget/fit.md
---
# x eget fit

スロットごとの最適なアセットへのルーティング (platform/* + runtime/*)


::: tip スロットごとに 1 行: `platform/<os>/<arch>`（6 スロット: darwin/linux/win × arm64/x64）、
さらに `runtime/<type>`（プラットフォーム非依存: pex whl jar pyz js sh py crate wasm）、

さらに `runtime/<type>/<x64|arm64>`（OS 連動: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node）。

空のスロットは dropped されます（プロジェクトが提供しないスロットには行ができません）。各 runtime スロットは最小のアセットを選びます。

スコアリング: platform/* は BISCORING（0-100+、しきい値=5）を使用、runtime/* は 0 固定。

`x eget assetfit` の逆です。assetfit はアセット単位（1 アセットに 1 ラベル）、fit はスロット単位（1 スロットに 1 アセット）。

読み取り専用の診断であり、`download` / `use` / `snap` / `resolve` には影響しません。
:::


## 使用例

ripgrep の 6 プラットフォーム + runtime スロット全体で最も良いアセット

```sh
x eget fit BurntSushi/ripgrep
```

h5i に無いプラットフォーム（空のスロットは dropped）

```sh
x eget fit h5i-dev/h5i
```

yml 出力（eget/collectedAt の中にネストされており、統計ツール向け）

```sh
x eget fit --yml BurntSushi/ripgrep
```

## 使用方法

```sh
x eget fit [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-t`, `--tag` | リリースのバージョンタグを指定する |
| `--pre-release` | プレリリース版を許可する（--tag が指定されていない場合のみ） |
