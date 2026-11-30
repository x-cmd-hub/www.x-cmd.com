---
url: /ja/mod/eget/lsasset.md
---
# x eget lsasset

リリースのアセットを統一された JSON として出力する（アセット選択パイプラインなし）


::: tip `x eget download` とデータ取得経路を共有する（API 失敗時は HTML にフォールバック）。ただしマニフェスト照合とアセット評価は行わず、リリースの生 JSON がそのまま得られる。
`jq` や x-cmd のツールにパイプしたり、eget が実際に見ている内容をデバッグしたり、より上位のスクリプトに独自の絞り込みを任せたりする用途。

`x eget html` との違い: `html` は API をスキップして HTML のみをスクレイプする（診断用）。`lsasset` はまず API を試し、フォールバックするので日常利用にはこちらが推奨。

出力形はソース（API か HTML）にかかわらず `{tag_name, assets:[{name, browser_download_url, size, digest}]}` に固定されている。
:::


## 使用例

最新リリースのすべてのアセットを一覧表示する

```sh
x eget lsasset BurntSushi/ripgrep
```

特定のタグのアセットを一覧表示する

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

jq にパイプしてファイル名を抽出する

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## 使用方法

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | リリースのバージョンテッグを指定する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--pre-release` | プレリリース版を許可する（--tag が指定されていない場合のみ） |
