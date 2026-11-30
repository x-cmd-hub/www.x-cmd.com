---
url: /ja/mod/str.md
---
# x str

高速な文字列操作モジュール。豊富な文字列操作を提供します。

大文字・小文字の変換、トリム、分割、置換、エンコード/デコード、

ハッシュ計算などをサポートしています。

低レベルモジュールであり、サブコマンドレベルのヘルプには対応していません。


::: tip これは低レベルの高性能モジュールであり、すべての TLDR 例はルートレベルにあります。
パイプ入力と引数入力の両方をサポートします。
:::

::: info `split` 系は `eval` を使って結果を呼び出し側のシェル配列に書き戻すため、
bash/zsh でのみ動作し、配列構文を持たないシェル（dash/sh など）では

動作しません。

必須の形式:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

最後の引数はコピー先配列名です。シェル間で挙動を揃えるため、

here-string 形式を推奨します。
:::


## 使用例

例: 文字列を大文字に変換

```sh
x str upper hello
```

例: パイプを使って文字列を小文字に変換

```sh
echo "Hello World" | x str lower
```

例: 文字列の両端の空白を除去

```sh
x str trim "  hello  "
```

例: 先頭の空白を除去

```sh
x str triml "  hello"
```

例: 末尾の空白を除去

```sh
x str trimr "hello  "
```

例: インデックス1〜3を取り出す（結果: bc）

```sh
x str slice abcdef 1:3
```

例: 最後の1文字を除いて取り出す（結果: abcde）

```sh
x str slice abcdef 0:-1
```

例: 最後の2文字を除いて取り出す（結果: abcd）

```sh
x str slice abcdef 0:-2
```

例: インデックス2から末尾まで取り出す（結果: cdef）

```sh
x str slice abcdef 2:
```

例: 先頭からインデックス3まで取り出す（結果: abc）

```sh
x str slice abcdef :3
```

例: 最後の3文字を取り出す（結果: def）

```sh
x str slice abcdef -3:
```

例: -5から-2まで取り出す（結果: bcd）

```sh
x str slice abcdef -5:-2
```

例: インデックス2から3文字を取り出す、Cスタイル（結果: cde）

```sh
x str substr abcdef 2 3
```

例: here-string で分割し、結果を配列 arr に書き込む

```sh
x str split "," arr <<<a,b,c
```

例: 分割してから配列の各要素を出力

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

例: コロンで分割し、各セグメントを1行ずつ出力

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

例: 最初の一致を置換

```sh
x str replace "hello world" world bash
```

例: すべての一致を置換

```sh
x str replace_all "a,b,a" a x
```

例: 複数の文字列をカンマで連結

```sh
x str join "," a b c
```

例: 文字列の長さを計算

```sh
x str len hello
```

例: 先頭が 'he' か確認

```sh
x str startswith "hello" "he"
```

例: 末尾が 'lo' か確認

```sh
x str endswith "hello" "lo"
```

例: Base64 エンコード

```sh
x str base64 hello
```

例: Base64 デコード

```sh
x str unbase64 aGVsbG8=
```

例: MD5 ハッシュを計算

```sh
x str md5 hello
```

例: SHA256 ハッシュを計算

```sh
x str sha256 hello
```

例: DOS の改行を Unix に変換

```sh
x str dos2unix file.txt
```

例: Unix の改行を DOS に変換

```sh
x str unix2dos file.txt
```

例: 文字を10回繰り返す

```sh
x str repeat "*" 10
```

例: 部分文字列の位置を検索

```sh
x str indexof "hello world" world
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x str upper](/ja/mod/str/upper.md) | 文字列を大文字に変換 |
| [x str lower](/ja/mod/str/lower.md) | 文字列を小文字に変換 |
| [x str trim](/ja/mod/str/trim.md) | 文字列の両端の空白文字を除去 |
| [x str triml](/ja/mod/str/triml.md) | 文字列の先頭の空白文字を除去 |
| [x str trimr](/ja/mod/str/trimr.md) | 文字列の末尾の空白文字を除去 |
| [x str split](/ja/mod/str/split.md) | 区切り文字で文字列を分割 |
| [x str replace](/ja/mod/str/replace.md) | 最初に一致した部分文字列を置換 |
| [x str replace_all](/ja/mod/str/replace_all.md) | すべて一致した部分文字列を置換 |
| [x str md5](/ja/mod/str/md5.md) | MD5 ハッシュ値を計算 |
| [x str sha256](/ja/mod/str/sha256.md) | SHA256 ハッシュ値を計算 |
| [x str base64](/ja/mod/str/base64.md) | Base64 エンコード |
| [x str unbase64](/ja/mod/str/unbase64.md) | Base64 デコード |
| [x str join](/ja/mod/str/join.md) | 区切り文字で複数の文字列を連結 |
| [x str len](/ja/mod/str/len.md) | 文字列の長さを計算 |
| [x str slice](/ja/mod/str/slice.md) | 部分文字列を取り出す（インデックスは0始まり）。2つのスタイル：
- slice: Pythonスタイル、開始:終了をコロンで区切る（例: 1:3、0:-1）。負のインデックスは末尾から数える
- substr: Cスタイル、開始位置と長さを指定（例: substr str 2 3） |
| [x str startswith](/ja/mod/str/startswith.md) | 文字列が指定した接頭辞で始まるか確認 |
| [x str endswith](/ja/mod/str/endswith.md) | 文字列が指定した接尾辞で終わるか確認 |
| [x str indexof](/ja/mod/str/indexof.md) | 文字列内で部分文字列の位置インデックスを検索 |
| [x str repeat](/ja/mod/str/repeat.md) | 文字列を指定した回数だけ繰り返す |
| [x str work](/ja/mod/str/work.md) | 文字列の一括処理フレームワーク |
| [x str ml](/ja/mod/str/ml.md) | 複数行テキストの処理（折り返し、トリムなど） |
| [x str regex](/ja/mod/str/regex.md) | 正規表現によるマッチング |
| [x str dos2unix](/ja/mod/str/dos2unix.md) | DOS/Windows の改行を Unix に変換 |
| [x str unix2dos](/ja/mod/str/unix2dos.md) | Unix の改行を DOS/Windows に変換 |
