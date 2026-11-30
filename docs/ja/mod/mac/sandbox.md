---
url: /ja/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox — macOS の sandbox-exec を包むラッパーです。`-0|-1|-3|-5|-9` で基本的な権限を設定し、権限の追加や削除ができるようになりました。

## 使用例

claudecode を開き、次へのアクセスを拒否: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

ルールセット 9 は既定ですべての権限を許可します。curl のインターネットへのアクセスを防ぐには --no-net を指定してください

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

ルールセット 0 は既定ですべての権限を拒否します。/bin/echo のようなコマンドを実行するには、--init とファイル /bin/echo の実行権限を指定してください

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

ルールセット 1 は、システムの bin フォルダへのアクセスと echo のような基本コマンドの実行に標準権限を提供します

```sh
x mac sb -1 /bin/echo hi
```

ルールセット 3 は、ls のような非対話型のコマンドラインツールの実行に標準権限を提供します

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

ルールセット 3 は、ls のような非対話型のコマンドラインツールの実行に標準権限を提供しますが、対象ディレクトリについてはユーザーによる許可が引き続き必要です

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

ルールセット 5 は、bash のような対話型 CLI アプリケーションの実行に標準権限を提供します

```sh
x mac sb -5 bash
```

ルールセット 5 は、`x-cmd ls` のようなターミナルアプリケーションの実行に標準権限を提供します

```sh
x mac sb -5 x-cmd ls
```

/tmp への書き込みアクセスを拒否。`touch /tmp/test.txt` は失敗するはずです。

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

特定のファイル `/etc/hosts` への読み取りアクセスを許可。`cat /etc/hosts` は成功するはずです。

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

`/tmp` へのすべてのファイルシステムアクセスを拒否。`ls /tmp` は失敗するはずです。

```sh
x mac sb -0 -d /tmp ls /tmp
```

## 使用方法

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | 指定した作業ディレクトリへのアクセスを許可 |
| `--wf`, `--workfile` |  | 指定した作業ファイルへのアクセスを許可 |
| `--trace` |  | デバッグ情報を指定したファイルに出力 |
| `-c`, `--code` |  | カスタムサンドボックスルールコードを追加 |
| `-q` |  | サンドボックスルールコードをクイックに追加 (短縮形) |
| `-a` |  | ファイルまたはパスに対する操作を許可。形式: `[rwx]:パス`。`r` 読み取り、`w` 書き込み、`x` 実行。`p` ファイルまたはサブディレクトリ (既定)。例: `r:/path/to/file` (ファイルを読み取る)、`w:/path/to/dir` (ディレクトリに書き込む)、`x:/bin/bash` (実行)、`d:/tmp` (ディレクトリおよびサブディレクトリ)、`f:/etc/hosts` (特定のファイル) |
| `-d` |  | ファイルまたはパスに対する操作を拒否。形式は -a と同じ |
| `-F` |  | 指定したパスへのファイルシステムアクセスを拒否 (x-denyfs) |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--dryrun` | 生成されたサンドボックスプロファイルを表示のみ、実行しない |
| `--pp`, `--print-policy` | 生成されたサンドボックスポリシーを表示 |
| `-9` | 既定ではすべての操作を許可 (allow default)。ユーザーは誤操作防止やプライバシー情報漏えい防止のために権限を減らすことができ、これによりブラックリスト方式で安全なサンドボックスを構築できます |
| `-1` | ルールセット 1 を使用 (x-ruleset-1)。システムの bin フォルダへのアクセスと基本コマンドの実行を許可します |
| `-3` | ルールセット 3 を使用 (x-ruleset-3)。非対話型のコマンドラインツールの実行を許可します |
| `-5` | ルールセット 5 を使用 (x-ruleset-5)。対話型 CLI アプリケーションの実行を許可します |
| `-8` | ルールセット 8 を使用 (x-ruleset-8)。クリップボードへのアクセスを許可します |
| `--init` | 初期化操作を許可 (x-init) |
| `--all` | すべてのファイルシステムへのアクセスを許可 (x-allow-rwx "/") |
| `--allrx` | 読み取りおよび実行権限を許可 (x-allow-allrx) |
| `--tty` | TTY へのアクセスを許可 (x-allow-tty) |
| `--no-tty` | TTY へのアクセスを拒否 (x-deny-tty) |
| `--homebin` | ユーザーのホーム bin ディレクトリへのアクセスを許可 |
| `--sysbin` | システム bin ディレクトリへのアクセスを許可 |
| `--home` | ユーザーのホームディレクトリへのアクセスを許可 |
| `--no-home` | ユーザーのホームディレクトリへのアクセスを拒否 |
| `--pwd` | 現在の作業ディレクトリへのアクセスを許可 |
| `--no-pwd` | 現在の作業ディレクトリへのアクセスを拒否 |
| `--ws` | ワークスペースディレクトリへのアクセスを許可 (.x-cmd のある最も新しいディレクトリ) |
| `--no-ws` | ワークスペースディレクトリへのアクセスを拒否 (.x-cmd のある最も新しいディレクトリ) |
| `--fork` | プロセスのフォークを許可 (x-allow-fork) |
| `--no-fork` | プロセスのフォークを拒否 (x-deny-fork) |
| `--net` | ネットワークアクセスを許可 (x-allow-net) |
| `--no-net` | ネットワークアクセスを拒否 (x-deny-net) |
| `--e` | ファイル存在チェックを許可 (x-allow-file-existence-check) |
| `--no-e` | ファイル存在チェックを拒否 (x-deny-file-existence-check) |
| `--ioctl` | ioctl 操作を許可 (x-allow-ioctl) |
| `--no-ioctl` | ioctl 操作を拒否 (x-deny-ioctl) |
| `--pb` | クリップボードへのアクセスを許可 (x-allow-pb) |
| `--no-pb` | クリップボードへのアクセスを拒否 (x-deny-pb) |
| `--root` | ルートファイルシステムへのアクセスを許可 (x-allow-rwx "/") |
| `--no-root` | ルートファイルシステムへのアクセスを拒否 (x-denyfs "/") |
