---
url: /ja/mod/webtop/container.md
---
# x webtop container

webtop コンテナの管理

## 使用例

webtop イメージから ubuntu-kde デスクトップシステムコンテナを作成する

```sh
x webtop container run ubuntu-kde
```

すべての webtop コンテナの一覧を表示する

```sh
x webtop container ps
```

x-webtop-40000 コンテナにログインして bash セッションを開く

```sh
x webtop container bash x-webtop-40000
```

x-webtop-40000 コンテナを停止する

```sh
x webtop container stop x-webtop-40000
```

すべての webtop コンテナを強制削除する

```sh
x webtop container rmfa
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | すべての webtop コンテナを強制削除する |
| [x webtop container run](#x-webtop-container-run) | webtop イメージから新しいコンテナを作成して実行する |
| [x webtop container ps](#x-webtop-container-ps) | すべての webtop コンテナを一覧表示する |
| [x webtop container stop](#x-webtop-container-stop) | webtop コンテナを停止する |
| [x webtop container restart](#x-webtop-container-restart) | Webtop コンテナを再起動する。 |
| [x webtop container start](#x-webtop-container-start) | 停止中の Webtop コンテナを起動する。 |
| [x webtop container rm](#x-webtop-container-rm) | webtop コンテナを削除する |
| [x webtop container pause](#x-webtop-container-pause) | webtop コンテナ内のすべてのプロセスを一時停止する |
| [x webtop container unpause](#x-webtop-container-unpause) | webtop コンテナ内のプロセスを再開する |
| [x webtop container bash](#x-webtop-container-bash) | webtop コンテナにログインして bash セッションを開く |
| [x webtop container all](#x-webtop-container-all) | ワンクリックですべての webtop コンテナを操作する |


### x webtop container rmfa

すべての webtop コンテナを強制削除する


- **使用方法**:

```sh
x webtop container|c rmfa
```

### x webtop container run

webtop イメージから新しいコンテナを作成して実行する


- **使用例**:

webtop イメージから ubuntu-kde デスクトップシステムのコンテナを作成する

```sh
x webtop container run ubuntu-kde
```

ubuntu-kde コンテナを作成し、コンテナの後缀として 007 を設定する

```sh
x webtop container run --name 007 ubuntu-kde
```

ubuntu-kde コンテナを作成し、ポート 40001 を使用するよう設定する

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **使用方法**:

```sh
x webtop container|c run <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop イメージ |


### x webtop container ps

すべての webtop コンテナを一覧表示する


- **使用方法**:

```sh
x webtop container|c ps [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | CSV 形式で出力する |


### x webtop container stop

webtop コンテナを停止する


- **使用例**:

x-webtop-40000 という名前のコンテナを停止する

```sh
x webtop container stop x-webtop-40000
```

サフィックス名が 40000 のコンテナを停止する

```sh
x webtop container stop 40000
```

ID が 1c574bbf68f1 のコンテナを停止する

```sh
x webtop container stop --id 1c574bbf68f1
```

すべての webtop コンテナを停止する

```sh
x webtop container stop --all
```

- **使用方法**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | すべての webtop コンテナを停止する |


### x webtop container stop --all

すべての webtop コンテナを停止する


- **使用方法**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Webtop コンテナを再起動する。


- **使用例**:

x-webtop-40000 という名前のコンテナを再起動する

```sh
x webtop container restart x-webtop-40000
```

サフィックス名が 40000 のコンテナを再起動する

```sh
x webtop container restart 40000
```

ID が 1c574bbf68f1 のコンテナを再起動する

```sh
x webtop container restart --id 1c574bbf68f1
```

- **使用方法**:

```sh
x webtop container|c restart <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


### x webtop container start

停止中の Webtop コンテナを起動する。


- **使用例**:

x-webtop-40000 という名前のコンテナを起動する

```sh
x webtop container start x-webtop-40000
```

サフィックス名が 40000 のコンテナを起動する

```sh
x webtop container start 40000
```

ID が 1c574bbf68f1 のコンテナを起動する

```sh
x webtop container start --id 1c574bbf68f1
```

- **使用方法**:

```sh
x webtop container|c start <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


### x webtop container rm

webtop コンテナを削除する


- **使用例**:

x-webtop-40000 という名前のコンテナを削除する

```sh
x webtop container rm x-webtop-40000
```

サフィックス名が 40000 のコンテナを削除する

```sh
x webtop container rm 40000
```

ID が 1c574bbf68f1 のコンテナを削除する

```sh
x webtop container rm --id 1c574bbf68f1
```

- **使用方法**:

```sh
x webtop container|c rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


### x webtop container pause

webtop コンテナ内のすべてのプロセスを一時停止する


- **使用例**:

x-webtop-40000 コンテナ内のすべてのプロセスを一時停止する

```sh
x webtop container pause x-webtop-40000
```

ID が 1c574bbf68f1 のコンテナ内のプロセスを一時停止する

```sh
x webtop container pause --id 1c574bbf68f1
```

webtop コンテナ内のすべてのプロセスを一時停止する

```sh
x webtop container pause --all
```

- **使用方法**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | コンテナ |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | すべての webtop コンテナ |


### x webtop container pause --all

すべての webtop コンテナ


- **使用方法**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

webtop コンテナ内のプロセスを再開する


- **使用例**:

x-webtop-40000 コンテナ内のすべてのプロセスを再開する

```sh
x webtop container unpause x-webtop-40000
```

ID が 1c574bbf68f1 のコンテナ内のプロセスを再開する

```sh
x webtop container unpause --id 1c574bbf68f1
```

webtop コンテナ内のすべてのプロセスを再開する

```sh
x webtop container unpause --all
```

- **使用方法**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | コンテナ |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | すべての webtop コンテナ |


### x webtop container unpause --all

すべての webtop コンテナ


- **使用方法**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

webtop コンテナにログインして bash セッションを開く


- **使用例**:

x-webtop-40000 コンテナにログインして bash セッションを開く

```sh
x webtop container bash x-webtop-40000
```

- **使用方法**:

```sh
x webtop container|c bash <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


### x webtop container all

ワンクリックですべての webtop コンテナを操作する


- **使用例**:

すべての webtop コンテナを停止する

```sh
x webtop container all stop
```

すべての webtop コンテナを再起動する

```sh
x webtop container all restart
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | webtop コンテナ内のすべてのプロセスを停止する |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | すべての webtop コンテナ内のプロセスを再開する |
| [x webtop container all start](#x-webtop-container-all-start) | すべての webtop コンテナを起動する |
| [x webtop container all restart](#x-webtop-container-all-restart) | すべての webtop コンテナを再起動する |
| [x webtop container all stop](#x-webtop-container-all-stop) | すべての webtop コンテナを停止する |


### x webtop container all pause

webtop コンテナ内のすべてのプロセスを停止する


- **使用方法**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

すべての webtop コンテナ内のプロセスを再開する


- **使用方法**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

すべての webtop コンテナを起動する


- **使用方法**:

```sh
x webtop container|c all start
```

### x webtop container all restart

すべての webtop コンテナを再起動する


- **使用方法**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

すべての webtop コンテナを停止する


- **使用方法**:

```sh
x webtop container|c all stop
```