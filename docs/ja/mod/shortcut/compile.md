---
url: /ja/mod/shortcut/compile.md
---
# x shortcut compile

ショートカット設定をシェル固有のコードファイルにコンパイルする

## 使用例

bash 用のエイリアスコードにコンパイルする

```sh
x shortcut compile bash
```

zsh 用のエイリアスコードにコンパイルする

```sh
x shortcut compile zsh
```

fish 用のエイリアスコードにコンパイルする

```sh
x shortcut compile fish
```

nu 用のエイリアスコードにコンパイルする

```sh
x shortcut compile nu
```

xonsh 用のエイリアスコードにコンパイルする

```sh
x shortcut compile xonsh
```

elvish 用のエイリアスコードにコンパイルする

```sh
x shortcut compile elvish
```

対応するすべてのシェルのエイリアスコードにコンパイルする

```sh
x shortcut compile all
```

## 使用方法

```sh
x shortcut compile <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | シェル名または 'all'<br>`all` &#124; `bash` &#124; `zsh` &#124; `posixshell` &#124; `fish` ... |
