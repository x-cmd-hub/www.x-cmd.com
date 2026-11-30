---
url: /ja/mod/pwsh.md
---
# x pwsh

WSL2 や Git Bash のターミナルから PowerShell を呼び出し、システム・プロセス・ディスク管理を一体化した Windows 管理機能を提供します

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | PowerShell の対話モードに入る |
| [x pwsh computer](#x-pwsh-computer) | コンピューターの状態を変更する |
| [x pwsh disk](#x-pwsh-disk) | ディスク管理 |
| [x pwsh ip](#x-pwsh-ip) | IP アドレス管理 |
| [x pwsh log](#x-pwsh-log) | システムログ管理 |
| [x pwsh perf](#x-pwsh-perf) | パフォーマンス管理 |
| [x pwsh part](#x-pwsh-part) | ディスクパーティション管理 |
| [x pwsh path](#x-pwsh-path) | システムパス管理 |
| [x pwsh ps](#x-pwsh-ps) | システムプロセス管理 |
| [x pwsh service](#x-pwsh-service) | システムバックグラウンドサービス管理 |
| [x pwsh kill](#x-pwsh-kill) | 実行中のプロセスを 1 つまたは複数停止する |
| [x pwsh lsof](#x-pwsh-lsof) | コンピューター情報を取得する |
| [x pwsh admin](#x-pwsh-admin) | 管理者識別子を使用する |
| [x pwsh setup](#x-pwsh-setup) | x-cmd を PowerShell 環境に注入する。Git Bash 環境でのみ使用できます |


### x pwsh --repl

PowerShell の対話モードに入る


- **使用方法**:

```sh
x pwsh --repl
```

### x pwsh computer

コンピューターの状態を変更する


- **使用方法**:

```sh
x pwsh computer
```

### x pwsh disk

ディスク管理


- **使用方法**:

```sh
x pwsh disk
```

### x pwsh ip

IP アドレス管理


- **使用方法**:

```sh
x pwsh ip [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-c`, `--csv` | IP アドレスの情報を CSV データ形式で表示する |
| `-j`, `--json` | IP アドレスの情報を JSON データ形式で表示する |
| `-l`, `--list` | IP アドレスの情報をリスト形式で表示する |


### x pwsh log

システムログ管理


- **使用方法**:

```sh
x pwsh log
```

### x pwsh perf

パフォーマンス管理


- **使用方法**:

```sh
x pwsh perf
```

### x pwsh part

ディスクパーティション管理


- **使用方法**:

```sh
x pwsh part
```

### x pwsh path

システムパス管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | WSL2 サブシステムのパス情報をインポートする |
| [x pwsh path ls](#x-pwsh-path-ls) | ディスクパーティションの情報を一覧表示する |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Git Bash の bash.exe のパスを取得する |


### x pwsh path import

WSL2 サブシステムのパス情報をインポートする


- **使用方法**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

ディスクパーティションの情報を一覧表示する


- **使用方法**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Git Bash の bash.exe のパスを取得する


- **使用方法**:

```sh
x pwsh path gitbash [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--unix` | Unix 形式でパスを出力する |
| `--windows` | Windows 形式でパスを出力する（デフォルト） |


### x pwsh ps

システムプロセス管理


- **使用方法**:

```sh
x pwsh ps
```

### x pwsh service

システムバックグラウンドサービス管理


- **使用方法**:

```sh
x pwsh service
```

### x pwsh kill

実行中のプロセスを 1 つまたは複数停止する


- **使用方法**:

```sh
x pwsh kill
```

### x pwsh lsof

コンピューター情報を取得する


- **使用方法**:

```sh
x pwsh lsof
```

### x pwsh admin

管理者識別子を使用する


- **使用方法**:

```sh
x pwsh admin
```

### x pwsh setup

x-cmd を PowerShell 環境に注入する。Git Bash 環境でのみ使用できます


- **使用方法**:

```sh
x pwsh setup|--setup
```