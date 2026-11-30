---
url: /ja/mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

BISCORING（双方向クロスプラットフォームスコアリング）を実行 — 対象プラットフォーム向けに設計されたアセットのみを数え、硬い競合のフォールバックは拒否する


::: tip `detect-test` と同じ形ですが、BISCORING を使います。各アセットは 6 つのプラットフォームすべてに対して採点されます。対象プラットフォームの候補は、そのプラットフォームでのスコアがクロスプラットフォームの最大値と等しい場合にのみ数えられます（そのプラットフォーム向けに「設計された」アセットである必要があります）。
アップストリームがバイナリを提供していない場合（例: darwin/amd64 の h5i）、単一プラットフォームのスコアリングはスコア 5 のハード競合フォールバックを返します。scoring2 は正しく失敗し、アップストリーム側の欠陥を 드러냅니다。

`x eget download` / `resolve` の既定アルゴリズムは引き続き scoring です。切り替えるには `___X_CMD_EGET_DETECT_MODE=scoring2` を設定してください。
:::


## 使用例

h5i の BISCORING 結果を見る（Intel Mac では fail するはず）

```sh
x eget detect-scoring2 h5i-dev/h5i
```

darwin/arm64 での BISCORING（aarch64-apple-darwin を選ぶはず）

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## 使用方法

```sh
x eget detect-scoring2 [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 対象プラットフォーム（デフォルトは現在のシステム） |
| `-t`, `--tag` |  | リリースのバージョhtagを指定する |
