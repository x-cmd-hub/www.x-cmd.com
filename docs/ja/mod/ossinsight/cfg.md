---
url: /ja/mod/ossinsight/cfg.md
---
# x ossinsight cfg

ossinsight モジュールの設定を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ossinsight cfg get](#x-ossinsight-cfg-get) | 設定項目を取得 |
| [x ossinsight cfg set](#x-ossinsight-cfg-set) | OSSInsight モジュールを設定する |
| [x ossinsight cfg ls](#x-ossinsight-cfg-ls) | 現在の設定をすべて表示 |


### x ossinsight cfg get

設定項目を取得


- **使用方法**:

```sh
x ossinsight cfg|--cfg get
```

### x ossinsight cfg set

OSSInsight モジュールを設定する


- **使用方法**:

```sh
x ossinsight cfg|--cfg set
```

### x ossinsight cfg ls

現在の設定をすべて表示


- **使用例**:

現在の設定を表示

```sh
x ossinsight cfg ls
```

エンドポイント設定を表示

```sh
x ossinsight cfg get endpoint
```

- **使用方法**:

```sh
x ossinsight cfg|--cfg ls
```