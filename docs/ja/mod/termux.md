---
url: /ja/mod/termux.md
---
# x termux

Android 向け包括的な Termux ユーティリティ。機能:
- パッケージ管理 (pkg ラッパー)
- システムプロパティ閲覧 (getprop ラッパー)
- Termux:API 連携 (sms、バッテリー、音量など)
- PRoot ディストリビューション管理 (root なしで Linux ディストリビューションを実行)



注意: Termux:API の機能を利用するには Termux:API アプリと termux-api パッケージをインストールする必要があります。


::: tip ショートカット:
- m = x termux (デフォルトのエイリアス)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## 使用例

termux 環境では、x-cmd は既定で m を x termux の略称として使用します。m は machine の頭文字です

```sh
m
```

Ubuntu ディストリビューションをインストール

```sh
x termux pd install ubuntu
```

Ubuntu ディストリビューションで bash を実行

```sh
x termux prun ubuntu bash
```

SMS 内容を読み込んで一覧表示

```sh
x termux sms ls
```

テキストメッセージを送信

```sh
x termux sms send -n <telephone number> <content>
```

入力したテキストを読み上げる

```sh
x termux say <read content>
```

デバイスを指定した時間（ミリ秒単位）で振動させます（デフォルト 200 ミリ秒）。

```sh
x termux vibrate <number>
```

termux 環境では、x-cmd は既定で m を x termux の略称として使用します。m は machine の頭文字です

```sh
m
```

Ubuntu ディストリビューションをインストール

```sh
x termux pd install ubuntu
```

Ubuntu ディストリビューションで bash を実行

```sh
x termux prun ubuntu bash
```

SMS 内容を読み込んで一覧表示

```sh
x termux sms ls
```

テキストメッセージを送信

```sh
x termux sms send -n <telephone number> <content>
```

入力したテキストを読み上げる

```sh
x termux say <read content>
```

デバイスを指定した時間（ミリ秒単位）で振動させます（デフォルト 200 ミリ秒）。

```sh
x termux vibrate <number>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x termux pkg](/ja/mod/termux/pkg.md) | Termux の pkg コマンドの拡張版。 |
| [x termux info](/ja/mod/termux/info.md) | Termux に関する情報を出力します。termux-info コマンドの出力を整形して表示します。 |
| [x termux prop](/ja/mod/termux/prop.md) | Termux の詳細なシステムプロパティ情報（ほぼ千項目）を出力します。getprop コマンドの出力を整形して表示します。 |
| [x termux vibrate](/ja/mod/termux/vibrate.md) | デバイスを指定した時間（ミリ秒単位）で振動させます（デフォルト 200 ミリ秒）。 |
| [x termux change-repo](/ja/mod/termux/change-repo.md) | Termux のソフトウェアソースミラーを変更し、パッケージのダウンロードを高速化または接続の問題を解決します。 |
| [x termux say](/ja/mod/termux/say.md) | システムの音声エンジンを呼び出して指定したテキストを読み上げます。 |
| [x termux battery](/ja/mod/termux/battery.md) | バッテリー状態を表示 |
| [x termux sms](/ja/mod/termux/sms.md) | モバイル SMS の管理。 |
| [x termux vol](/ja/mod/termux/vol.md) | Android デバイスの音量レベル（メディア音量、通話音量など）を取得または設定します。 |
| [x termux open](/ja/mod/termux/open.md) | ファイルまたはネットワークリンクを開きます。ファイルマネージャーやブラウザを開いて関連リソースを表示できるのは、Termux 内で使用している場合のみです。 |
| [x termux browse](/ja/mod/termux/browse.md) | ネットワークリンクを開きます。ブラウザを開いてページに移動できるのは、Termux 内で使用している場合のみです。 |
| [x termux prepare](/ja/mod/termux/prepare.md) | Termux での x-cmd の動作を良好にするために必要なパッケージをインストールします |
| [x termux proot](/ja/mod/termux/proot.md) | ユーザースペース実装の `chroot`。非特権ユーザーでも Termux 内で Linux ディストリビューションや隔離されたファイルシステムを実行できます。 |
| [x termux proot-distro](/ja/mod/termux/proot-distro.md) | Termux 向け PRoot ベースの Linux ディストリビューションマネージャー。Ubuntu や Debian などのディストリビューションを簡単にインストールして起動できます。 |
| [x termux alpine](/ja/mod/termux/alpine.md) | Alpine Linux ディストリビューション。ショートカット: 'x termux alp' |
| [x termux archlinux](/ja/mod/termux/archlinux.md) | Arch Linux ディストリビューション。ショートカット: 'x termux arch' |
| [x termux debian](/ja/mod/termux/debian.md) | Debian Linux ディストリビューション。ショートカット: 'x termux deb' |
| [x termux fedora](/ja/mod/termux/fedora.md) | Fedora Linux ディストリビューション。ショートカット: 'x termux fed' |
| [x termux ubuntu](/ja/mod/termux/ubuntu.md) | Ubuntu Linux ディストリビューション。ショートカット: 'x termux ubu' |
| [x termux suse](/ja/mod/termux/suse.md) | SUSE Linux ディストリビューション。ショートカット: 'x termux suse' |
| [x termux prun](/ja/mod/termux/prun.md) | 指定したディストリビューション内でコマンドを実行します。`x termux pd run` と同じです。 |
