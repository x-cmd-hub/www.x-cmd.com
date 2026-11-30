---
url: /ja/mod/theme/feature.md
---
# x theme feature

現在のテーマの feature を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | グローバルなテーマ feature を設定します。terminal 環境を指定しない場合は、デフォルトの terminal 環境の値が変更されます。 |
| [x theme feature try](#x-theme-feature-try) | 現在の terminal 環境のテーマ feature を設定する |
| [x theme feature reload](#x-theme-feature-reload) | 現在の環境の feature 設定を再読み込みする |
| [x theme feature cat](#x-theme-feature-cat) | グローバルの feature 設定ファイルを表示する |
| [x theme feature get](#x-theme-feature-get) | 現在の環境で指定した feature の値を取得する |


### x theme feature use

グローバルなテーマ feature を設定します。terminal 環境を指定しない場合は、デフォルトの terminal 環境の値が変更されます。



::: tip symbol topic をカスタマイズする場合、symbol の形式は (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;) となり、SEP は任意の 1 文字にできます
例: symbol --custom /$/$/%/
:::


- **使用例**:

グローバルなテーマ feature を、transient 機能がデフォルトで有効になるように設定する

```sh
x theme feature use transient_enable always
```

グローバルなテーマ feature を、transient 機能がデフォルトで無効になるように設定する

```sh
x theme feature use transient_enable never
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | transient 機能を有効にする |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | transient cwd 機能を有効にすると、異なるディレクトリでプロンプトが表示されます。 |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | transient cwd 機能を有効にすると、transient ps1 に時間が表示されます |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | symbol 機能を選択する |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | emoji 機能を選択する |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | コマンドの実行時間を記録する、この機能に対応しているテーマは一部のみ |


### x theme feature use transient_enable

transient 機能を有効にする


- **使用方法**:

```sh
x theme feature use transient_enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

transient cwd 機能を有効にすると、異なるディレクトリでプロンプトが表示されます。


- **使用方法**:

```sh
x theme feature use transient_cwd <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

transient cwd 機能を有効にすると、transient ps1 に時間が表示されます


- **使用方法**:

```sh
x theme feature use transient_time <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

symbol 機能を選択する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | 既存の symbol topic を選択する |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | カスタム symbol topic |


### x theme feature use symbol --topic

既存の symbol topic を選択する


- **使用方法**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | topic 名<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

カスタム symbol topic


- **使用方法**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | symbol 文字列 |


### x theme feature use emoji

emoji 機能を選択する


- **使用例**:

現在のテーマにコーヒー emoji を使う

```sh
x theme feature try emoji ☕
```

curl を使って現在のテーマに天気 emoji を取得する

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **使用方法**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | カスタム emoji<br>`undefined` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | 既存の emoji topic を選択する |


### x theme feature use emoji --topic

既存の emoji topic を選択する


- **使用方法**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | topic 名 |


### x theme feature use zshplugin

デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **使用方法**:

```sh
x theme feature use zshplugin <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

コマンドの実行時間を記録する、この機能に対応しているテーマは一部のみ


- **使用方法**:

```sh
x theme feature use exectime <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

現在の terminal 環境のテーマ feature を設定する



::: tip symbol topic をカスタマイズする場合、symbol の形式は (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;) となり、SEP は任意の 1 文字にできます
例: symbol --custom /$/$/%/
:::


- **使用例**:

現在の terminal 環境のテーマを設定します。transient 機能はデフォルトで有効です。

```sh
x theme feature try transient_enable always
```

現在の terminal 環境のテーマを設定します。transient 機能はデフォルトで無効です。

```sh
x theme feature try transient_enable never
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | transient 機能を有効にする |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | transient cwd 機能を有効にすると、異なるディレクトリでプロンプトが表示されます。 |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | transient cwd 機能を有効にすると、transient ps1 に時間が表示されます |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | symbol 機能を選択する |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | emoji 機能を選択する |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | コマンドの実行時間を記録する、この機能に対応しているテーマは一部のみ |


### x theme feature try transient_enable

transient 機能を有効にする


- **使用方法**:

```sh
x theme feature try transient_enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

transient cwd 機能を有効にすると、異なるディレクトリでプロンプトが表示されます。


- **使用方法**:

```sh
x theme feature try transient_cwd <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

transient cwd 機能を有効にすると、transient ps1 に時間が表示されます


- **使用方法**:

```sh
x theme feature try transient_time <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

symbol 機能を選択する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | 既存の symbol topic を選択する |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | カスタム symbol topic |


### x theme feature try symbol --topic

既存の symbol topic を選択する


- **使用方法**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | topic 名<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

カスタム symbol topic


- **使用方法**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | symbol 文字列 |


### x theme feature try emoji

emoji 機能を選択する


- **使用例**:

現在のテーマにコーヒー emoji を使う

```sh
x theme feature try emoji ☕
```

curl を使って現在のテーマに天気 emoji を取得する

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **使用方法**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | カスタム emoji<br>`undefined` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | 既存の emoji topic を選択する |


### x theme feature try emoji --topic

既存の emoji topic を選択する


- **使用方法**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | topic 名 |


### x theme feature try zshplugin

デフォルトの zsh プラグインを読み込む (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **使用方法**:

```sh
x theme feature try zshplugin <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

コマンドの実行時間を記録する、この機能に対応しているテーマは一部のみ


- **使用方法**:

```sh
x theme feature try exectime <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 戦略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

現在の環境の feature 設定を再読み込みする


- **使用方法**:

```sh
x theme feature reload
```

### x theme feature cat

グローバルの feature 設定ファイルを表示する


- **使用方法**:

```sh
x theme feature cat
```

### x theme feature get

現在の環境で指定した feature の値を取得する


- **使用方法**:

```sh
x theme feature get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 機能<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
