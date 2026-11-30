---
url: /ja/mod/umami/cfg.md
---
# x umami cfg

umami モジュールの設定を管理する

## 使用方法

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | 設定項目を出力する |
| [x umami cfg set](#x-umami-cfg-set) | Umami モジュールを設定する |


### x umami cfg cat

設定項目を出力する


- **使用方法**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

Umami モジュールを設定する


- **使用例**:

アクセストークンを設定する

```sh
x umami cfg set token=<your-token>
```

トークンとエンドポイントを設定する

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

プロファイルを指定してトークンを設定する

```sh
x umami cfg set token=<token> --profile myprofile
```

現在の設定を表示する

```sh
x umami cfg cat
```

- **使用方法**:

```sh
x umami cfg|--cfg set <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
