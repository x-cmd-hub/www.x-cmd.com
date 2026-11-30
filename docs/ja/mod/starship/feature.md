---
url: /ja/mod/starship/feature.md
---
# x starship feature

現在のテーマの機能を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | グローバルテーマ機能を設定します。ターミナル環境を指定しない場合は、デフォルトのターミナル環境の値が変更されます。 |
| [x starship feature cat](#x-starship-feature-cat) | グローバルの feature 設定ファイルを表示する |
| [x starship feature get](#x-starship-feature-get) | 現在の環境で指定した feature の値を取得する |


### x starship feature use

グローバルテーマ機能を設定します。ターミナル環境を指定しない場合は、デフォルトのターミナル環境の値が変更されます。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **使用方法**:

```sh
x starship feature use zshplugin <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

グローバルの feature 設定ファイルを表示する


- **使用方法**:

```sh
x starship feature cat
```

### x starship feature get

現在の環境で指定した feature の値を取得する


- **使用方法**:

```sh
x starship feature get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 機能<br>`zshplugin` |
