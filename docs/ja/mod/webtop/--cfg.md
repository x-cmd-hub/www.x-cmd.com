---
url: /ja/mod/webtop/--cfg.md
---
# x webtop --cfg

設定管理

## 使用例

デフォルトの Ubuntu システム環境と KDE デスクトップ環境を設定する

```sh
x webtop --cfg set os=ubuntu desktop=kde
```

すべての設定を表示する

```sh
x webtop --cfg cat
```

## 使用方法

```sh
x webtop --cfg|cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop --cfg cat](#x-webtop-cfg-cat) | 設定項目を出力する |
| [x webtop --cfg set](#x-webtop-cfg-set) | Webtop コンテナの起動設定を行う |
| [x webtop --cfg get](#x-webtop-cfg-get) | webtop の設定を出力する |


### x webtop --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x webtop --cfg|cfg cat
```

### x webtop --cfg set

Webtop コンテナの起動設定を行う


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x webtop --cfg set os=](#x-webtop-cfg-set-os) | システム環境 |
| [x webtop --cfg set desktop=](#x-webtop-cfg-set-desktop) | デスクトップ環境 |
| [x webtop --cfg set timezone=](#x-webtop-cfg-set-timezone) | タイムゾーン |
| [x webtop --cfg set locale=](#x-webtop-cfg-set-locale) | ロケール（デフォルト言語の制御に使用） |
| [x webtop --cfg set user=](#x-webtop-cfg-set-user) | HTTP Basic 認証のユーザー名（デフォルトは abc） |
| [x webtop --cfg set password=](#x-webtop-cfg-set-password) | HTTP Basic 認証のパスワード（デフォルトは abc）。未設定の場合は認証なし |


### x webtop --cfg set os=

システム環境


- **使用方法**:

```sh
x webtop --cfg|cfg set os= <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `ubuntu` &#124; `debian` &#124; `alpine` &#124; `arch` &#124; `fedora` |


### x webtop --cfg set desktop=

デスクトップ環境


- **使用方法**:

```sh
x webtop --cfg|cfg set desktop= <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `kde` &#124; `mate` &#124; `xfce` &#124; `i3` &#124; `icewm` ... |


### x webtop --cfg set timezone=

タイムゾーン


- **使用方法**:

```sh
x webtop --cfg|cfg set timezone= <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `auto` |


### x webtop --cfg set locale=

ロケール（デフォルト言語の制御に使用）


- **使用方法**:

```sh
x webtop --cfg|cfg set locale= <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `auto` &#124; `en_US.UTF-8` |


### x webtop --cfg set user=

HTTP Basic 認証のユーザー名（デフォルトは abc）


- **使用方法**:

```sh
x webtop --cfg|cfg set user= <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg set password=

HTTP Basic 認証のパスワード（デフォルトは abc）。未設定の場合は認証なし


- **使用方法**:

```sh
x webtop --cfg|cfg set password= <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | `abc` |


### x webtop --cfg get

webtop の設定を出力する


- **使用方法**:

```sh
x webtop --cfg|cfg get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 設定キー<br>`os` &#124; `desktop` &#124; `timezone` &#124; `locale` &#124; `user` ... |
