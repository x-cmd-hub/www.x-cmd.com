---
url: /ja/mod/keyring/set.md
---
# x keyring set

keychain にパスワードを書き込む。namespace のデフォルトは x-cmd-&lt;UID&gt;。パスワードは stdin で渡す(または tty の無音プロンプト)


::: tip
位置引数の順序: 先に service、次に任意の password。namespace は位置引数ではなく、`--ns` で指定します。
:::


## 使用例

tty 上でパスワードを無音プロンプトで入力

```sh
x keyring set github alice
```

スクリプトでは stdin で渡す(printf を推奨、echo は避ける)

```sh
printf '%s' "$pw" | x keyring set github alice
```

デフォルト namespace を上書きして deploy-bot 専用の領域を持たせる

```sh
x keyring set --ns deploy-bot github alice
```

## 使用方法

```sh
x keyring set [FLAGS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | service 名 |
| `#2` | password(省略すると stdin / tty プロンプトから読み取る) |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ns`, `--namespace` | namespace 名(デフォルト x-cmd-&lt;UID&gt;) |
