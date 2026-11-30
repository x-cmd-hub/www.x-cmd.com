---
url: /ja/mod/hashdir.md
---
# x hashdir

すべてのファイルとサブディレクトリを再帰的に走査することで、ディレクトリ

内容の暗号学的ハッシュ値を計算します。出力には各ファイルのハッシュ値と

相対パスが含まれるため、ディレクトリの整合性の検証や経時変化の検出に

利用できます。



アルゴリズムを指定しない場合、デフォルトは MD5 です。


::: tip 出力形式: "&lt;ハッシュ値&gt; &lt;相対パス&gt;"
ディレクトリはハッシュ値なしでパスだけ表示します

ファイルはアルファベット順にソートし、出力を安定させます
:::


## 使用例

例: ディレクトリ内容の MD5 ハッシュ値を計算する（デフォルトアルゴリズム）

```sh
x hashdir /path/to/dir
```

例: ディレクトリの MD5 ハッシュ値を計算する

```sh
x hashdir --md5 /path/to/dir
```

例: ディレクトリの SHA1 ハッシュ値を計算する

```sh
x hashdir --sha1 /path/to/dir
```

例: ディレクトリの SHA256 ハッシュ値を計算する

```sh
x hashdir --sha256 /path/to/dir
```

例: ディレクトリの SHA384 ハッシュ値を計算する

```sh
x hashdir --sha384 /path/to/dir
```

例: ディレクトリの SHA512 ハッシュ値を計算する

```sh
x hashdir --sha512 /path/to/dir
```

例: ディレクトリのハッシュ値をファイルに保存して後で比較する

```sh
x hashdir --sha1 ./project > project.sha1
```

例: 現在のディレクトリハッシュ値と期待値を比較する

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

例: バージョン管理用のベースラインハッシュを作成する

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

例: Web ディレクトリの SHA512 ハッシュ値を計算する

```sh
x hashdir --sha512 /var/www
```

例: 設定ディレクトリのハッシュ値を計算する

```sh
x hashdir --sha256 /etc/nginx
```

例: 現在のディレクトリのハッシュ値をファイル名順に並べて表示する

```sh
x hashdir --md5 . | sort
```

例: バックアップディレクトリのハッシュ値を計算して保存する

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

例: ソースディレクトリと配布ディレクトリを比較する

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

例: git でディレクトリの変更を追跡する

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## 使用方法

```sh
x hashdir [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--md5` |  | MD5 アルゴリズムでディレクトリのハッシュ値を計算する（デフォルト） |
| `--sha1` |  | SHA1 アルゴリズムでディレクトリのハッシュ値を計算する |
| `--sha256` |  | SHA256 アルゴリズムでディレクトリのハッシュ値を計算する |
| `--sha384` |  | SHA384 アルゴリズムでディレクトリのハッシュ値を計算する |
| `--sha512` |  | SHA512 アルゴリズムでディレクトリのハッシュ値を計算する |
