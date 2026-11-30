---
url: /ja/mod/git/part.md
---
# x git part

部分リポジトリ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | Git リポジトリをスパースクローンします。最上位のファイルのみを含めます |
| [x git part ls](#x-git-part-ls) | `git ls-tree` の短縮エイリアス。ツリーオブジェクトの内容を一覧表示します |
| [x git part set](#x-git-part-set) | `x git part checkout set` の短縮エイリアス。 部分 checkout の対象ファイルとディレクトリを指定します |
| [x git part add](#x-git-part-add) | `x git part checkout add` の短縮エイリアス。 部分 checkout にファイルやフォルダを追加します |
| [x git part checkout](#x-git-part-checkout) | 部分 checkout モード管理。'git sparse-checkout' のラッパー |


### x git part cl

Git リポジトリをスパースクローンします。最上位のファイルのみを含めます


- **使用方法**:

```sh
x git part cl|clone <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リモートリポジトリの URL |


### x git part ls

`git ls-tree` の短縮エイリアス。ツリーオブジェクトの内容を一覧表示します


- **使用方法**:

```sh
x git part ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 参照を指定します。デフォルトは HEAD |


### x git part set

`x git part checkout set` の短縮エイリアス。 部分 checkout の対象ファイルとディレクトリを指定します


- **使用方法**:

```sh
x git part set <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | ファイルまたはディレクトリ |


### x git part add

`x git part checkout add` の短縮エイリアス。 部分 checkout にファイルやフォルダを追加します


- **使用方法**:

```sh
x git part add <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | ファイルまたはディレクトリ |


### x git part checkout

部分 checkout モード管理。'git sparse-checkout' のラッパー


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | 部分 checkout を初期化する |
| [x git part checkout ls](#x-git-part-checkout-ls) | 部分 checkout のファイルとフォルダを一覧表示します |
| [x git part checkout set](#x-git-part-checkout-set) | 部分 checkout の対象ファイルとディレクトリを設定します |
| [x git part checkout add](#x-git-part-checkout-add) | 部分 checkout にファイルやフォルダを追加します |
| [x git part checkout disable](#x-git-part-checkout-disable) | 部分 checkout モードを無効にします。 完全リポジトリモードに戻ります |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | 部分 checkout モードを再適用 |


### x git part checkout init

部分 checkout を初期化する


- **使用方法**:

```sh
x git part checkout|co init
```

### x git part checkout ls

部分 checkout のファイルとフォルダを一覧表示します


- **使用方法**:

```sh
x git part checkout|co ls
```

### x git part checkout set

部分 checkout の対象ファイルとディレクトリを設定します


- **使用方法**:

```sh
x git part checkout|co set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイル名またはディレクトリ名。［デフォルトはすべてのファイルとディレクトリ］ |


### x git part checkout add

部分 checkout にファイルやフォルダを追加します


- **使用方法**:

```sh
x git part checkout|co add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイルまたはディレクトリ |


### x git part checkout disable

部分 checkout モードを無効にします。 完全リポジトリモードに戻ります


- **使用方法**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

部分 checkout モードを再適用


- **使用方法**:

```sh
x git part checkout|co reapply
```