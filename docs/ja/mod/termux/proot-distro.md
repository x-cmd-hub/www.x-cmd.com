---
url: /ja/mod/termux/proot-distro.md
---
# x termux proot-distro

Termux 向け PRoot ベースの Linux ディストリビューションマネージャー。Ubuntu や Debian などのディストリビューションを簡単にインストールして起動できます。

## 使用例

サポートされているディストリビューションを一覧表示

```sh
x termux pd ls
```

Ubuntu ディストリビューションをインストール

```sh
x termux pd install ubuntu
```

Ubuntu ディストリビューションを起動

```sh
x termux pd run ubuntu
```

Ubuntu ディストリビューションにログイン

```sh
x termux pd login ubuntu
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | 元の termux-proot-distro を改造した新しい proot-distro のコードベースを作成する予定です。

再開可能なダウンロードを保証するため、curl の代わりに aria2 を使用します（同時実行数は 2 に制限）。中国大陸のユーザー向けに、一部の GitHub アドレスは自動的に Codeberg のアドレスに変換されます。

したがって、ユーザーは mirror コマンドで手動でミラーソースを設定する必要はありません。

proot-distro は安全性を確保するためにイメージのハッシュサムを検証するため、ダウンロードはそれに応じてリダイレクトされます。

このコマンドはまだ実験的な段階です。 |
| [x termux proot-distro install](#x-termux-proot-distro-install) | 指定したディストリビューションをインストールします。 |
| [x termux proot-distro run](#x-termux-proot-distro-run) | 指定したディストリビューションでコマンドを実行します。`x termux pg login` に似ていますが、ディストリビューションを自動的にダウンロードしてインストールします。

今後さらに docker run 風の機能が追加される予定です。

login と同様に、proot コンテナの作成には時間がかかるため、Android デバイスで Termux _APP の省電力設定が有効になっていると、作成時間にばらつきが出る可能性があります（自分のデバイスでは 2 秒から 10 秒まで変動しますが、省電力をオフにすると 2 秒で安定します）。 |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | proot-distro の実行環境を準備します。通常は手動で呼び出す必要はありません。

実装は pkg で proot と proot-distro をインストールする方式で、run サブコマンドが内部で必要に応じて自動的に呼び出します。 |
| [x termux proot-distro help](#x-termux-proot-distro-help) | このヘルプ情報を表示する |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | 指定したディストリビューションをバックアップする |
| [x termux proot-distro list](#x-termux-proot-distro-list) | サポートされているディストリビューションとインストール状況の一覧を表示する |
| [x termux proot-distro login](#x-termux-proot-distro-login) | 指定したディストリビューションのログインシェルを起動する |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | 指定したディストリビューションを削除します。警告：このコマンドはデータを破壊します！ |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | インストール済みのディストリビューションの名前を変更する |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | 指定したディストリビューションをゼロから再インストールします。警告：このコマンドはデータを破壊します！ |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | 指定したディストリビューションを復元します。警告：このコマンドはデータを破壊します！ |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | ダウンロード済みファイルのキャッシュをクリアする |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | ディストリビューションから/へファイルをコピーする |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | ディストリビューションのルートディレクトリを格納しているディレクトリを表示します。 |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | 指定したディストリビューションのルートディレクトリに入ります。 |


### x termux proot-distro cnpatch

元の termux-proot-distro を改造した新しい proot-distro のコードベースを作成する予定です。

再開可能なダウンロードを保証するため、curl の代わりに aria2 を使用します（同時実行数は 2 に制限）。中国大陸のユーザー向けに、一部の GitHub アドレスは自動的に Codeberg のアドレスに変換されます。

したがって、ユーザーは mirror コマンドで手動でミラーソースを設定する必要はありません。

proot-distro は安全性を確保するためにイメージのハッシュサムを検証するため、ダウンロードはそれに応じてリダイレクトされます。

このコマンドはまだ実験的な段階です。


- **使用方法**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

指定したディストリビューションをインストールします。


- **使用方法**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

指定したディストリビューションでコマンドを実行します。`x termux pg login` に似ていますが、ディストリビューションを自動的にダウンロードしてインストールします。

今後さらに docker run 風の機能が追加される予定です。

login と同様に、proot コンテナの作成には時間がかかるため、Android デバイスで Termux _APP の省電力設定が有効になっていると、作成時間にばらつきが出る可能性があります（自分のデバイスでは 2 秒から 10 秒まで変動しますが、省電力をオフにすると 2 秒で安定します）。


- **使用例**:

Debian ディストリビューションで ls /bin を実行する

```sh
x termux pd run debian ls /bin
```

Alpine ディストリビューションで sh を実行する

```sh
x termux pd run alpine sh
```

- **使用方法**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

proot-distro の実行環境を準備します。通常は手動で呼び出す必要はありません。

実装は pkg で proot と proot-distro をインストールする方式で、run サブコマンドが内部で必要に応じて自動的に呼び出します。


- **使用方法**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

このヘルプ情報を表示する


- **使用方法**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

指定したディストリビューションをバックアップする


- **使用方法**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

サポートされているディストリビューションとインストール状況の一覧を表示する


- **使用方法**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

指定したディストリビューションのログインシェルを起動する


- **使用方法**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

指定したディストリビューションを削除します。警告：このコマンドはデータを破壊します！


- **使用方法**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

インストール済みのディストリビューションの名前を変更する


- **使用方法**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

指定したディストリビューションをゼロから再インストールします。警告：このコマンドはデータを破壊します！


- **使用方法**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

指定したディストリビューションを復元します。警告：このコマンドはデータを破壊します！


- **使用方法**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

ダウンロード済みファイルのキャッシュをクリアする


- **使用方法**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

ディストリビューションから/へファイルをコピーする


- **使用方法**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

ディストリビューションのルートディレクトリを格納しているディレクトリを表示します。


- **使用方法**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

指定したディストリビューションのルートディレクトリに入ります。


- **使用方法**:

```sh
x termux proot-distro|pd cd
```