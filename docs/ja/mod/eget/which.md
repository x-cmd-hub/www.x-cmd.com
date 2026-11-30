---
url: /ja/mod/eget/which.md
---
# x eget which

スナップキャッシュされたバイナリのフルパスを調べる（展開もダウンロードもせず、キャッシュされたパスのみ返す）

## 使用例

owner/repo でキャッシュパスを調べる

```sh
x eget which BurntSushi/ripgrep
```

名前だけで調べる（owner は x install で自動的に解決される）

```sh
x eget which rg
```

短縮プレフィックスで forge を指定する

```sh
x eget which gh:cli/cli
```

owner/repo でキャッシュパスを調べる

```sh
x eget which BurntSushi/ripgrep
```

名前だけで調べる（owner は x install で自動的に解決される）

```sh
x eget which rg
```

短縮プレフィックスで forge を指定する

```sh
x eget which gh:cli/cli
```

## 使用方法

```sh
x eget which
```