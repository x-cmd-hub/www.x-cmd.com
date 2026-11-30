---
url: /ja/mod/abox/start.md
---
# x abox start

新しい abox コンテナを起動する


::: tip コンテナ名を指定しない場合は、既定で "abox-0" が使われます。
--pass または --key を使う場合、--port の指定が必要です。
:::


## 使用例

SSH 公開鍵とポートマッピングでコンテナを起動する

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

デフォルトのコンテナを削除する

```sh
x abox rm
```

デフォルトのコンテナを起動する（SSH なし）

```sh
x abox start
```

ランダムパスワードでコンテナを起動し、SSH で接続する（パスワードは起動出力で確認）

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

SSH 公開鍵で mybox という名前のコンテナを起動し、対応する秘密鍵で接続する

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

ホストの Docker を共有してコンテナを起動する（コンテナ内で docker コマンドが直接使える）

```sh
x abox start --dind
```

## 使用方法

```sh
x abox start [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--key` |  | SSH 公開鍵ファイルのパス（--port が必要） |
| `--pass` |  | SSH パスワード（--port が必要、"-" を指定するとランダムパスワードを自動生成） |
| `--port`, `-p` |  | SSH ポートマッピング（ホストポート） |
| `--name`, `-n` |  | コンテナ名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--dind` | ホストの Docker ソケットをマウントし、コンテナ内からホストの Docker を使えるようにする（x docker run --dind と同じ） |
