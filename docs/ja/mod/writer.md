---
url: /ja/mod/writer.md
---
# x writer

AI モデルでテキストを処理する

## 使用例

AI を使って中国語に翻訳

```sh
echo hello world | @zh
```

AI を使って中国語に翻訳

```sh
@zh hello world
```

AI を使ってスペイン語に翻訳

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

テキストの中国語要約を生成

```sh
cat ./txt | @zh abs
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x writer init](/ja/mod/writer/init.md) | 対話モードでプロキシ設定を初期化する |
| [x writer --cfg](/ja/mod/writer/--cfg.md) | AI モデルとデフォルト動作の設定管理 |
| [x writer abs](/ja/mod/writer/abs.md) | テキストの要約を書く |
| [x writer refine](/ja/mod/writer/refine.md) | テキストを，推敲する |
| [x writer expand](/ja/mod/writer/expand.md) | テキストを展開する |
| [x writer tran](/ja/mod/writer/tran.md) | テキストを翻訳する |
| [x writer explain](/ja/mod/writer/explain.md) | テキストを説明する |
| [x writer polish](/ja/mod/writer/polish.md) | 文章を推敲して，文をより優雅で親しみやすいものにする |
