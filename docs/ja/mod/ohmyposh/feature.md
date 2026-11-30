---
url: /ja/mod/ohmyposh/feature.md
---
# x ohmyposh feature

現在のテーマの feature を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | グローバルのテーマ feature を設定します。ターミナル環境を指定しない場合は、デフォルトのターミナル環境の値が変更されます。 |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | グローバル feature 設定ファイルを表示する |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | 現在の環境で指定した feature の値を取得する |


### x ohmyposh feature use

グローバルのテーマ feature を設定します。ターミナル環境を指定しない場合は、デフォルトのターミナル環境の値が変更されます。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **使用方法**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

グローバル feature 設定ファイルを表示する


- **使用方法**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

現在の環境で指定した feature の値を取得する


- **使用方法**:

```sh
x ohmyposh feature get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
