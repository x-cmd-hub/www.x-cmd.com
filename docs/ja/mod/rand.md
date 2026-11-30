---
url: /ja/mod/rand.md
---
# x rand

UUID、整数、浮動小数点数、文字列、メールアドレス、IP アドレスなどのランダムなデータを生成します

## 使用例

例: 0 から 32767 までのランダムな整数を生成します

```sh
x rand
```

例: 0 から 32767 までのランダムな整数を生成します

```sh
x rand int
```

例: 1 から 100 までのランダムな整数を生成します

```sh
x rand int 1 100
```

例: 0 から 100 の間で、小数点以下 4 桁のランダムな浮動小数点数を生成します

```sh
x rand float 0 100 4
```

例: ランダムな 6 桁の数字を生成します

```sh
x rand digit 6
```

例: UUID を生成します

```sh
x rand uuid
```

例: UUIDv7 形式の一意識別子を生成します

```sh
x rand uuidv7
```

例: 16 文字のランダムな文字列を生成します

```sh
x rand string 16
```

例: 8 文字のランダムな文字列を 5 個生成します

```sh
x rand string 8 5
```

例: 10 文字のランダムな英字列を生成します

```sh
x rand alpha 10
```

例: 12 文字のランダムな英数字列を生成します

```sh
x rand alphanum 12
```

例: ランダムな小文字 8 文字を生成します

```sh
x rand lower 8
```

例: ランダムな大文字 8 文字を生成します

```sh
x rand upper 8
```

例: ランダムなメールアドレスを生成します

```sh
x rand email
```

例: ランダムなメールアドレスを 5 個生成します

```sh
x rand email 5
```

例: ランダムな IP アドレスを生成します

```sh
x rand ip
```

例: ランダムな IP アドレスを 10 個生成します

```sh
x rand ip 10
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x rand uuid](/ja/mod/rand/uuid.md) | UUID（Universally Unique Identifier）を生成します |
| [x rand uuidv7](/ja/mod/rand/uuidv7.md) | UUIDv7 形式の一意識別子を生成します |
| [x rand int](/ja/mod/rand/int.md) | 指定した範囲のランダムな整数を生成します |
| [x rand float](/ja/mod/rand/float.md) | 指定した範囲のランダムな浮動小数点数を生成します |
| [x rand decimal](/ja/mod/rand/decimal.md) | 0 から 1 の間のランダムな小数を生成します |
| [x rand digit](/ja/mod/rand/digit.md) | 指定した長さのランダムな数字列を生成します |
| [x rand string](/ja/mod/rand/string.md) | ランダムな文字列を生成します（文字、数字、特殊記号を含む） |
| [x rand alpha](/ja/mod/rand/alpha.md) | ランダムな英字列を生成します |
| [x rand alphanum](/ja/mod/rand/alphanum.md) | ランダムな英数字列を生成します |
| [x rand lower](/ja/mod/rand/lower.md) | ランダムな小文字の英字列を生成します |
| [x rand upper](/ja/mod/rand/upper.md) | ランダムな大文字の英字列を生成します |
| [x rand email](/ja/mod/rand/email.md) | ランダムなメールアドレスを生成します |
| [x rand ip](/ja/mod/rand/ip.md) | ランダムな IPv4 アドレスを生成します |
