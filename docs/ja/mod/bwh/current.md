---
url: /ja/mod/bwh/current.md
---
# x bwh current

現在の VPS 設定を表示または変更します。

## 使用例

現在の環境に対して VEID を設定します。  後のコマンドが影響する VPS を指定します。

```sh
x bwh current set veid=<new_veid>
```

現在の VPS 設定（設定ファイルのパス、プロファイル名、VEID、API キー、プロキシ設定）をコンソールに出力します。

```sh
x bwh current print
```

現在の VPS 設定ファイルのパスを取得し、変数 `x_` に代入します。

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

現在選択されている VPS の VEID を取得します。

```sh
x bwh current getor veid
```

現在の VPS の API キーを設定します。

```sh
x bwh current import apikey:=<API KEY>
```

清除当前 VPS 的配置变量。

```sh
x bwh current clear
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | 現在の VPS フィールドの値を設定し、変数として現在の環境に保存し、複数のフィールドを一度に設定できます |
| [x bwh current ls](#x-bwh-current-ls) | 現在の VPS のすべてのフィールドの値を一覧表示します |
| [x bwh current lsi](#x-bwh-current-lsi) | 現在の VPS のすべてのフィールドと対応する環境変数を一覧表示します |
| [x bwh current get](#x-bwh-current-get) | 現在の VPS の対応するフィールドの値を取得し、stdout に出力します |
| [x bwh current get_](#x-bwh-current-get) | 获取当前 VPS 对应 profile 字段的值，然后赋值给指定变量 `x_` |
| [x bwh current getor](#x-bwh-current-getor) | 获取当前 VPS 对应字段的值，没有的话取默认值，然后输出到 stdout |
| [x bwh current print](#x-bwh-current-print) | 展现当前 VPS 的指定参数信息。 |
| [x bwh current import](#x-bwh-current-import) | 获取当前 VPS 对应字段的值，然后赋值给对应的变量，可以一次赋值多个变量 |
| [x bwh current clear](#x-bwh-current-clear) | 清除指定 config yml 文件，空使用 default config |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

現在の VPS フィールドの値を設定し、変数として現在の環境に保存し、複数のフィールドを一度に設定できます


- **使用方法**:

```sh
x bwh current set
```

### x bwh current ls

現在の VPS のすべてのフィールドの値を一覧表示します


- **使用方法**:

```sh
x bwh current ls
```

### x bwh current lsi

現在の VPS のすべてのフィールドと対応する環境変数を一覧表示します


- **使用方法**:

```sh
x bwh current lsi
```

### x bwh current get

現在の VPS の対応するフィールドの値を取得し、stdout に出力します


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | 查看当前 VPS 的 VEID |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | 查看当前 VPS 的 API Key |
| [x bwh current get config](#x-bwh-current-get-config) | 查看当前 VPS 的配置文件路径 |
| [x bwh current get profile](#x-bwh-current-get-profile) | 查看当前 VPS 环境的 profile name 字段的值 |


### x bwh current get veid

查看当前 VPS 的 VEID


- **使用方法**:

```sh
x bwh current get veid
```

### x bwh current get apikey

查看当前 VPS 的 API Key


- **使用方法**:

```sh
x bwh current get apikey
```

### x bwh current get config

查看当前 VPS 的配置文件路径


- **使用方法**:

```sh
x bwh current get config
```

### x bwh current get profile

查看当前 VPS 环境的 profile name 字段的值


- **使用方法**:

```sh
x bwh current get profile
```

### x bwh current get_

获取当前 VPS 对应 profile 字段的值，然后赋值给指定变量 `x_`


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | 查看当前 VPS 的配置文件路径 |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | 查看当前 VPS 环境的 profile name 字段的值 |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | 查看当前 VPS 的 VEID |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | 查看当前 VPS 的 API Key |


### x bwh current get_ config

查看当前 VPS 的配置文件路径


- **使用方法**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

查看当前 VPS 环境的 profile name 字段的值


- **使用方法**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

查看当前 VPS 的 VEID


- **使用方法**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

查看当前 VPS 的 API Key


- **使用方法**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

获取当前 VPS 对应字段的值，没有的话取默认值，然后输出到 stdout


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | 获取当前 VPS 的 VEID 字段的值，然后输出到 stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | 获取当前 VPS 的 API Key 字段的值，然后输出到 stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | 获取当前 VPS 的配置文件的路径，然后输出到 stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | 获取当前 VPS 环境的配置文件 name 字段的值，然后输出到 stdout |


### x bwh current getor veid

获取当前 VPS 的 VEID 字段的值，然后输出到 stdout


- **使用方法**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

获取当前 VPS 的 API Key 字段的值，然后输出到 stdout


- **使用方法**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

获取当前 VPS 的配置文件的路径，然后输出到 stdout


- **使用方法**:

```sh
x bwh current getor config
```

### x bwh current getor profile

获取当前 VPS 环境的配置文件 name 字段的值，然后输出到 stdout


- **使用方法**:

```sh
x bwh current getor profile
```

### x bwh current print

展现当前 VPS 的指定参数信息。


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | 展现当前 VPS 的配置信息文件 |
| [x bwh current print profile](#x-bwh-current-print-profile) | 展现当前 VPS 环境的配置文件 |
| [x bwh current print veid](#x-bwh-current-print-veid) | 展现当前 VPS 的 VEID |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | 展现当前 VPS 的 API Key |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | 展现当前 VPS 的代理信息 |


### x bwh current print config

展现当前 VPS 的配置信息文件


- **使用方法**:

```sh
x bwh current print config
```

### x bwh current print profile

展现当前 VPS 环境的配置文件


- **使用方法**:

```sh
x bwh current print profile
```

### x bwh current print veid

展现当前 VPS 的 VEID


- **使用方法**:

```sh
x bwh current print veid
```

### x bwh current print apikey

展现当前 VPS 的 API Key


- **使用方法**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

展现当前 VPS 的代理信息


- **使用方法**:

```sh
x bwh current print proxy
```

### x bwh current import

获取当前 VPS 对应字段的值，然后赋值给对应的变量，可以一次赋值多个变量


- **使用方法**:

```sh
x bwh current import
```

### x bwh current clear

清除指定 config yml 文件，空使用 default config


- **使用方法**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **使用方法**:

```sh
x bwh current let
```