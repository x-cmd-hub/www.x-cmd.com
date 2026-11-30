---
url: /ja/mod/hash.md
---
# x hash

ファイルまたは標準入力の暗号ハッシュチェックサムを計算します。

MD5、SHA1、SHA256、SHA384、SHA512 アルゴリズムに対応しています。

利用可能なシステムツール（md5sum、sha1sum、shasum など）を自動的に検出し、

必要に応じて cosmo ツールにフォールバックします。



assert（出力付き）または match（サイレント、スクリプト向け）を使ってファイルの整合性を検証できます。


::: tip サポートするアルゴリズム：
- md5: 32 桁の 16 進文字（128 ビット）
- sha1: 40 桁の 16 進文字（160 ビット）
- sha256: 64 桁の 16 進文字（256 ビット）
- sha384: 96 桁の 16 進文字（384 ビット）
- sha512: 128 桁の 16 進文字（512 ビット）



人が読む検証出力には "assert" を使用します。

スクリプトには "match" を使用します（0/1/2 を返し、出力なし）。

"verify" は "assert" のエイリアスです。
:::


## 使用例

例: file.txt の SHA1 ハッシュを計算する

```sh
x hash file.txt
```

例: ファイルの MD5 ハッシュを計算する

```sh
x hash md5 file.txt
```

例: ファイルの SHA1 ハッシュを計算する

```sh
x hash sha1 file.txt
```

例: ファイルの SHA256 ハッシュを計算する

```sh
x hash sha256 file.txt
```

例: ファイルの SHA384 ハッシュを計算する

```sh
x hash sha384 file.txt
```

例: ファイルの SHA512 ハッシュを計算する

```sh
x hash sha512 file.txt
```

例: ファイルのすべてのハッシュ形式（MD5/SHA1/SHA256/SHA384/SHA512）を表示する

```sh
x hash info file.txt
```

例: パイプ入力のテキストのハッシュを計算する

```sh
echo "hello" | x hash
```

例: 改行なし文字列の SHA256 を計算する

```sh
echo -n "password" | x hash sha256
```

例: 複数の .txt ファイルの MD5 を計算する

```sh
x hash md5 *.txt
```

例: 複数の種類のファイルの SHA256 を計算する

```sh
x hash sha256 *.py *.sh
```

例: ファイルの MD5 ハッシュを検証する（一致/不一致メッセージを表示）

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

例: ファイルのハッシュを検証する（assert のエイリアス）

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

例: ファイルのハッシュをサイレントで比較（一致時 0、不一致時 1 を返す、スクリプト向け）

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

例: ファイルのハッシュが想定から変更されたかを確認する

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

例: ダウンロードした ISO ファイルの整合性を検証する

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

例: cosmo ハッシュツールをインストールして高速化する

```sh
x hash speedup
```

例: 監査のためにシステムファイルのハッシュを計算する

```sh
x hash md5 /etc/passwd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hash md5](/ja/mod/hash/md5.md) | MD5 ハッシュサムを計算する（128ビット、32桁の16進文字） |
| [x hash sha1](/ja/mod/hash/sha1.md) | SHA1 ハッシュサムを計算する（160ビット、40桁の16進文字） |
| [x hash sha256](/ja/mod/hash/sha256.md) | SHA256 ハッシュサムを計算する（256ビット、64桁の16進文字） |
| [x hash sha384](/ja/mod/hash/sha384.md) | SHA384 ハッシュサムを計算する（384ビット、96桁の16進文字） |
| [x hash sha512](/ja/mod/hash/sha512.md) | SHA512 ハッシュサムを計算する（512ビット、128桁の16進文字） |
| [x hash info](/ja/mod/hash/info.md) | ファイルのすべてのハッシュ形式（MD5、SHA1、SHA256、SHA384、SHA512）を表示する |
| [x hash assert](/ja/mod/hash/assert.md) | ファイルのハッシュを指定した期待値と照合します（長さからアルゴリズムを自動判定）。一致・不一致はログ出力で表示します。一致時は 0、不一致時は 1 を返します。"verify" は "assert" のエイリアスです。 |
| [x hash match](/ja/mod/hash/match.md) | ファイルのハッシュを期待値とサイレントで照合します（スクリプト向け）。一致時 0、不一致時 1、算法不明時 2 を返します。出力はありません。 |
| [x hash speedup](/ja/mod/hash/speedup.md) | cosmo ハッシュツールをインストールして高速化する |
