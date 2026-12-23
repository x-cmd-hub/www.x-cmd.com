---
url: /ja/mod/bwh/--cfg.md
---
# x bwh --cfg

設定ファイルを管理します。


::: warning
x bwh --cfg load コマンドで関連ファイルの内容を読み込んだ後、現在のターミナル環境では x bwh --cfg cat コマンドでファイル内容を表示できません。
:::


## 使用例

設定ファイルの設定項目 veid の値を 1234567 に、apikey の値を private_XXXXXXXX に設定する

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

X という名前の profile ファイル内の veid の値を取得し、標準出力に出力する

```sh
x bwh --cfg get --profile X veid
```

config yml ファイルの対応するフィールドの値を取得し、対応する変数に代入して標準出力に出力する

```sh
x bwh --cfg var veid=veid && echo $veid
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | VEID と API KEY の値を再度設定する |
| [x bwh --cfg load](#x-bwh-cfg-load) | config yml ファイルを指定して対応する接頭辞の変数を生成する変数を読み込む。空の場合はデフォルト config を使用する |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | config yml ファイルが生成する対応する接頭辞を指定した変数をアンロードする |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | config yml ファイルが生成する対応する接頭辞を指定した変数を再読み込みする。空の場合はデフォルト config を使用する |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | 指定した変数接頭辞を持つ変数が読み込まれているかどうかを判定する |
| [x bwh --cfg current](#x-bwh-cfg-current) | 現在のプロファイル情報を表示する |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | 設定ファイルを削除する |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | 設定ファイルを読み込んで表示する |
| [x bwh --cfg set](#x-bwh-cfg-set) | 設定ファイルの設定項目 veid と apikey に対応する値を設定する |
| [x bwh --cfg get](#x-bwh-cfg-get) | 設定ファイルの設定情報を取得する |
| [x bwh --cfg var](#x-bwh-cfg-var) | 設定ファイル用の変数を設定する |


### x bwh --cfg init

VEID と API KEY の値を再度設定する


- **使用例**:

VEID と API KEY の値を再度設定する

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **使用方法**:

```sh
x bwh --cfg init <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

config yml ファイルを指定して対応する接頭辞の変数を生成する変数を読み込む。空の場合はデフォルト config を使用する


- **使用例**:

指定した config yml ファイルを読み込む

```sh
x bwh --cfg load <config yml file>
```

- **使用方法**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

config yml ファイルが生成する対応する接頭辞を指定した変数をアンロードする


- **使用例**:

指定した config yml ファイルをアンロードする

```sh
x bwh --cfg unload <config yml file>
```

- **使用方法**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

config yml ファイルが生成する対応する接頭辞を指定した変数を再読み込みする。空の場合はデフォルト config を使用する


- **使用例**:

指定した config yml ファイルを再読み込みする

```sh
x bwh --cfg reload <config yml file>
```

- **使用方法**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

指定した変数接頭辞を持つ変数が読み込まれているかどうかを判定する


- **使用方法**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

現在のプロファイル情報を表示する


- **使用方法**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

設定ファイルを削除する


- **使用例**:

test という名前のプロファイル情報を削除する

```sh
x bwh --cfg rm --profile test
```

- **使用方法**:

```sh
x bwh --cfg rm <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

設定ファイルを読み込んで表示する


- **使用例**:

demo_config.yml という名前の設定ファイルの内容を読み込んで表示する

```sh
x bwh --cfg cat --config demo_config.yml
```

- **使用方法**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

設定ファイルの設定項目 veid と apikey に対応する値を設定する


- **使用例**:

設定ファイルの設定項目 veid の値を 1234567 に、apikey の値を private_XXXX に設定する

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **使用方法**:

```sh
x bwh --cfg set <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

設定ファイルの設定情報を取得する


- **使用例**:

プロファイル名が test である veid の値を取得する

```sh
x bwh --cfg get --profile test veid
```

- **使用方法**:

```sh
x bwh --cfg get <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

設定ファイル用の変数を設定する


- **使用例**:

プロファイル変数 veid の値を veid の値に設定し、veid の値を標準出力に印字する

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **使用方法**:

```sh
x bwh --cfg var <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` |  |
