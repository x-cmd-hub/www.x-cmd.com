---
url: /ja/mod/shodan/alert.md
---
# x shodan alert

アラート管理

## 使用例

ネットワークアラートの詳細を表示するインタラクティブ UI

```sh
x shodan alert ls
```

ネットワークアラートの詳細を表示するターミナルテーブル

```sh
x shodan alert ll
```

アラート ID を基準にアラートを削除

```sh
x shodan alert rm <alert ID>
```

アラートに関連付けられた IP アドレスを 1.1.1.1 に変更する

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

ネットワークアラートの詳細を取得

```sh
x shodan alert info <alert ID>
```

対象ホスト 8.8.8.8 に対して "google" という名前の Shodan アラートを作成します。アラートは 300 秒後に失効します

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

利用可能なトリガー名、マッチングルール、説明を表示する

```sh
x shodan alert trigger ls
```

ターミナルテーブルでデータを表示

```sh
x shodan alert trigger ll
```

指定したトリガーを指定した &lt;Alert ID&gt; に追加します。このトリガーは対象ホスト 8.8.8.8 のポート 22 を監視します。

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

&lt;trigger name&gt; が検出されたときにアラートを発報する

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

ホワイトリストから削除; 指定したトリガーの通知の受信を再開する

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | ネットワークアラートの詳細を表示するインタラクティブ UI |
| [x shodan alert ll](#x-shodan-alert-ll) | ネットワークアラートの詳細を表示するターミナルテーブル |
| [x shodan alert info](#x-shodan-alert-info) | ネットワークアラートの詳細を取得 |
| [x shodan alert create](#x-shodan-alert-create) | ネットワーク範囲を監視するアラートを作成 |
| [x shodan alert rm](#x-shodan-alert-rm) | アラートを削除 |
| [x shodan alert edit](#x-shodan-alert-edit) | アラートで監視対象のネットワークを編集 |
| [x shodan alert trigger](#x-shodan-alert-trigger) | トリガーの管理 |


### x shodan alert ls

ネットワークアラートの詳細を表示するインタラクティブ UI


- **使用方法**:

```sh
x shodan alert ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--csv` | 生の CSV データを出力 |
| `--app` | インタラクティブ UI でデータを表示 |


### x shodan alert ll

ネットワークアラートの詳細を表示するターミナルテーブル


- **使用方法**:

```sh
x shodan alert ll
```

### x shodan alert info

ネットワークアラートの詳細を取得


- **使用方法**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--csv` | 生の CSV データを出力 |
| `--app` | ターミナルテーブルでデータを表示 |


### x shodan alert create

ネットワーク範囲を監視するアラートを作成


- **使用方法**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラートの名前 |
| `#2` | IP アドレス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--expire` | アラートをアクティブに保つ秒数 |
| `--json` | 生の JSON データを出力 |
| `--app` | YAML 形式でデータを表示 |


### x shodan alert rm

アラートを削除


- **使用方法**:

```sh
x shodan alert rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |


### x shodan alert edit

アラートで監視対象のネットワークを編集


- **使用方法**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |
| `#2` | IP アドレス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--app` | トリガー条件に一致した指定サービスを無視する |


### x shodan alert trigger

トリガーの管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | ホワイトリストに追加; トリガー条件に一致した指定サービスを無視する。 |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | ホワイトリストから削除; 指定したトリガーの通知の受信を再開する |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | トリガーを有効化; 指定したトリガー条件が満たされたときに通知を受け取る |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | トリガーを無効化; 指定したトリガーの通知の受信を停止する |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | 利用可能なトリガーのリストを取得 |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | ターミナルテーブルでデータを表示 |


### x shodan alert trigger add

ホワイトリストに追加; トリガー条件に一致した指定サービスを無視する。


- **使用方法**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |
| `#2` | トリガー名 |
| `#3` | "ip:ポート" の形式で指定したサービス (例: "1.1.1.1:80") |


### x shodan alert trigger rm

ホワイトリストから削除; 指定したトリガーの通知の受信を再開する


- **使用方法**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |
| `#2` | トリガー名 |


### x shodan alert trigger enable

トリガーを有効化; 指定したトリガー条件が満たされたときに通知を受け取る


- **使用方法**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |
| `#2` | トリガー名 |


### x shodan alert trigger disable

トリガーを無効化; 指定したトリガーの通知の受信を停止する


- **使用方法**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アラート ID |
| `#2` | トリガー名 |


### x shodan alert trigger ls

利用可能なトリガーのリストを取得


- **使用方法**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--csv` | 生の CSV データを出力 |
| `--app` | インタラクティブ UI でデータを表示 |


### x shodan alert trigger ll

ターミナルテーブルでデータを表示


- **使用方法**:

```sh
x shodan alert trigger ll
```