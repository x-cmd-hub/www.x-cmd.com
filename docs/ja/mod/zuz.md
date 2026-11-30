---
url: /ja/mod/zuz.md
---
# x zuz

このモジュールは tar、gz、xz、7z、zst、zip、bz、Z、rar（展開のみ）など、複数の展開形式に対応しています。システムソフトウェアを優先して使用しますが、利用できない場合は必要なソフトウェア（7zip、zstd など）を自動的にダウンロードします。


::: tip 圧縮と展開はよく使われるため、x-cmd は 2 つのエイリアスも提供しています:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## 使用例

指定したファイルまたはフォルダーを指定した形式のアーカイブに圧縮する。

```sh
x z <file name>.<Compression format> <file or folder>
```

指定したアーカイブを指定したディレクトリに展開します。デフォルトはカレントディレクトリです。

```sh
x uz <Compressed file name> <Target directory>
```

指定したファイルを展開し、展開後に元のファイルを削除する。

```sh
x uzr <Compressed file name>
```

test.tar.gz ファイル内のファイルを一覧表示します

```sh
x zuz ls <Compressed file name>
```
![zuz ミーム画像](https://imgs.xkcd.com/comics/tar.png)

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x zuz z](/ja/mod/zuz/z.md) | ファイルを圧縮する |
| [x zuz uz](/ja/mod/zuz/uz.md) | ファイルを解凍する |
| [x zuz uzr](/ja/mod/zuz/uzr.md) | ファイルを解凍してから元のファイルを削除する |
| [x zuz ls](/ja/mod/zuz/ls.md) | 圧縮ファイルの中身を一覧表示する |
| [x zuz show](/ja/mod/zuz/show.md) | zuz がサポートするファイル形式を表示する |
