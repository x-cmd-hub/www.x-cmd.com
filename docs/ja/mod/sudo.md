---
url: /ja/mod/sudo.md
---
# x sudo

sudo/doas/su をラップし、ユーザーの PATH と環境変数を特権プロセスでも

そのまま使えるようにしたまま、権限を上げてコマンドを実行します。


::: tip フォールバック順：まず sudo、次に doas、最後に su。
sudo の認証に失敗した場合は、su で再試行するか確認します。
:::

::: tip su と sudo の違い：su は `su <user> -s /bin/sh <script>` 経由で実行され、
現在のユーザーのパスワードではなく root のパスワードを必要とし、

既定で root に切り替えます。

--suuser でユーザーを指定でき、未指定の場合は root になります。
:::

::: tip なぜ裸の sudo ではなく x sudo なのか：例えば `x env use jq` で HOME の下に jq を
インストールした場合、sudo は PATH をリセットするため `sudo jq` は

"command not found" になります。PATH が保持される `x sudo jq` は正常に動きます。

HOME 配下にインストールしたソフトウェア（node、python など）でも同様です。
:::


## 使用例

root 権限でシステムの hosts ファイルを編集する

```sh
x sudo vim /etc/hosts
```

パッケージインデックスを更新する（sudo/doas/su を自動で選択）

```sh
x sudo apt update
```

su を使って指定したユーザーとして実行する

```sh
x sudo --suuser admin whoami
```

sudo で x-cmd コマンドを実行する（PATH を保持）

```sh
x sudo hostname set myhost
```

## 使用方法

```sh
x sudo <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | 権限を上げて実行するコマンドと引数 |
