---
url: /ja/mod/eget/lsassetmap.md
---
# x eget lsassetmap

各プラットフォームの最良候補を TSV で出力する（独立した診断で、ダウンロード選択には影響しない）


::: tip `x eget lsasset` と同じリリース JSON だが、出力は 6 行（darwin/linux/win × arm64/amd64）だけ。各プラットフォームについて「このプラットフォームで eget が選ぶもの」を示す。空のスロットはそのプラットフォームにスコア閾値を超えたアセットがないことを意味する。
`lsasset` との違い: `lsasset` はすべての生アセットを列挙するが、lsassetmap はプラットフォームごとに最良の 1 つだけを列挙する。`resolve` / `download` / `use` / `snap` のアセット選択には影響しない。読み取り専用の診断。

ユースケース: 現在のプラットフォームの最良スコアが異常に低い（ barely 5 を超える程度）ときは、他のプラットフォームがはるかに高いスコアか確認する。`--system` の指定ミスや上流側の欠落を示唆する。
:::


## 使用例

6 つのプラットフォームにわたる ripgrep の最良アセットを確認する

```sh
x eget lsassetmap BurntSushi/ripgrep
```

h5i にアセットがないプラットフォームを洗い出す

```sh
x eget lsassetmap h5i-dev/h5i
```

特定のタグについて 6 プラットフォームのマップを表示する

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## 使用方法

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | リリースのバージョンテッグを指定する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--pre-release` | プレリリース版を許可する（--tag が指定されていない場合のみ） |
