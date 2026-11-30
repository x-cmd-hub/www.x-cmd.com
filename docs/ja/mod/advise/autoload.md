---
url: /ja/mod/advise/autoload.md
---
# x advise autoload

x-cmd のコマンド補完の自動ロードモードを管理する


::: tip auto: 自動ロード（デフォルト）。x-cmd/advise と bash/zsh-completion を読み込む前に、bash/zsh-completion と carapace がすでに読み込み済みかを確認し、x-cmd の補完に上書きされないようにします。
all: x-cmd コマンドに加えて、x-cmd/advise と bash/zsh-completion を含むすべての補完を読み込みます。

x: x-cmd/advise と bash/zsh-completion を読み込まずに、x-cmd コマンドの補完のみを読み込みます。

never: x-cmd のコマンド補完機能をすべて無効にします。
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | 現在の自動ロードモードを取得する（デフォルトは auto） |
| [x advise autoload set](#x-advise-autoload-set) | 現在の自動ロードモードを設定する |


### x advise autoload get

現在の自動ロードモードを取得する（デフォルトは auto）


- **使用方法**:

```sh
x advise autoload get
```

### x advise autoload set

現在の自動ロードモードを設定する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | 自動ロード（デフォルト）。x-cmd/advise と bash/zsh-completion を読み込む前に、bash/zsh-completion と carapace がすでに読み込み済みかを確認し、x-cmd の補完に上書きされないようにします |
| [x advise autoload set all](#x-advise-autoload-set-all) | すべての補完（x-cmd コマンドおよび x-cmd/advise、bash/zsh-completion）を読み込む |
| [x advise autoload set x](#x-advise-autoload-set-x) | x-cmd/advise や bash/zsh-completion を読み込まずに、x-cmd コマンドの補完のみを読み込む |
| [x advise autoload set never](#x-advise-autoload-set-never) | x-cmd のコマンド補完機能をすべて無効にする |


### x advise autoload set auto

自動ロード（デフォルト）。x-cmd/advise と bash/zsh-completion を読み込む前に、bash/zsh-completion と carapace がすでに読み込み済みかを確認し、x-cmd の補完に上書きされないようにします


- **使用方法**:

```sh
x advise autoload set auto
```

### x advise autoload set all

すべての補完（x-cmd コマンドおよび x-cmd/advise、bash/zsh-completion）を読み込む


- **使用方法**:

```sh
x advise autoload set all
```

### x advise autoload set x

x-cmd/advise や bash/zsh-completion を読み込まずに、x-cmd コマンドの補完のみを読み込む


- **使用方法**:

```sh
x advise autoload set x
```

### x advise autoload set never

x-cmd のコマンド補完機能をすべて無効にする


- **使用方法**:

```sh
x advise autoload set never
```