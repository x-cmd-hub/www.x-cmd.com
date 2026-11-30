---
url: /ja/mod/cd/--relm.md
---
# x cd --relm

relm の管理


::: tip relm 名 [ws&#124;git&#124;nm&#124;lm] はすでに使用されています。
:ws   現在の .x-cmd ワークスペースのルートディレクトリを指します

  :git  現在の .git ディレクトリを指します

  :nm   現在の .node_modules ディレクトリを指します

  :lm   現在の .lua_modules ディレクトリを指します
:::


## 使用例

環境変数で定義されたすべての relm 値を一覧表示する

```sh
c -r ls
```

git という名前の relm ディレクトリを取得する

```sh
c -r get git
```

カスタムパスのエイリアスを定義し、対応するディレクトリに移動する

```sh
c -r set t /path/to/directory
c :t

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | 定義済みおよびカスタム relm を一覧表示する |
| [x cd --relm set](#x-cd-relm-set) | カスタム relm ディレクトリを設定する |
| [x cd --relm get](#x-cd-relm-get) | 指定した relm ディレクトリを取得する |
| [x cd --relm rm](#x-cd-relm-rm) | 指定した relm ディレクトリを削除する |
| [x cd --relm cd](#x-cd-relm-cd) | 指定した relm ディレクトリに移動する |


### x cd --relm ls

定義済みおよびカスタム relm を一覧表示する


- **使用方法**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

カスタム relm ディレクトリを設定する


- **使用方法**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | relm 名 |
| `#2` | ディレクトリパス |


### x cd --relm get

指定した relm ディレクトリを取得する


- **使用方法**:

```sh
x cd --relm|-r get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | relm 名 |


### x cd --relm rm

指定した relm ディレクトリを削除する


- **使用方法**:

```sh
x cd --relm|-r rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | relm 名 |


### x cd --relm cd

指定した relm ディレクトリに移動する


- **使用方法**:

```sh
x cd --relm|-r cd <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | relm 名 |
