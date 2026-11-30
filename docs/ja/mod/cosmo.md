---
url: /ja/mod/cosmo.md
---
# x cosmo

cosmo シリーズアプリケーションとは、Cosmopolitan C Library でコンパイルされたソフトウェアツールを指します。Cosmopolitan は Justine Tunney が開発したオープンソースプロジェクトで、C/C++ プログラムを Windows、Linux、macOS などの複数のオペレーティングシステムで実行できるユニバーサルバイナリにコンパイルすることを目的としています。仮想マシンやインタプリタは必要ありません。

Cosmopolitan プロジェクトの詳細については、https://justine.lol/cosmopolitan/ をご覧ください。


::: tip
"x cosmo &lt;bin&gt;" はデフォルトで APE ローダー（初回使用時に自動的にダウンロードされます）を使用してバイナリを実行します。これは "x cosmo --aperun &lt;bin&gt;" と同等です。
:::


## 使用例

使用するプログラム対話的に選択

```sh
x cosmo
```

cosmo の lua を使用

```sh
x cosmo lua
```

lua を指定したディレクトリにインストールする

```sh
x cosmo -i lua <target directory>
```

TUI を使用して、現在の PATH 変数のディレクトリリストからディレクトリを選択し、そのディレクトリに `make` をインストールします

```sh
x cosmo -i make
```
## はじめに



cosmo モジュールは、[Cosmopolitan Libc](https://github.com/jart/cosmopolitan) シリーズでビルドされたバイナリをすばやく導入して使うことを支援します。



:::info

Cosmopolitan Libc は C を Java のように「一度コンパイルすればどこでも動く」言語に変えます。ただしインタプリタも仮想マシンも不要です。

代わりに標準の GCC と Clang を再設定し、POSIX 承認されたポリグロット形式を出力させます。Linux + Mac + Windows + FreeBSD + OpenBSD + NetBSD + BIOS でネイティブに動き、性能は可能な限り高く、サイズは想像できる限りに小さく収まります。

これは伝説的なプログラマ [Justin Tunney](https://justine.lol/) によるものです。彼女の作品を見れば、あなたも降参するでしょう!

:::



このモジュールはバイナリ実行に既定で cosmo APE ローダーを用います:


- WINE や WSL のような環境で cosmo バイナリを直接実行したときの起動問題を避けられます
- 起動にかかる時間がより短く済みます



さらに、このモジュールは次も提供します:


- 対話的な UI: `x cosmo` と入力すると、すべての cosmo バイナリが対話的な一覧で表示されます。検索が扱いやすくなり、入力ミスを減らせます。
- グローバルインストール: `x cosmo -i` コマンドで、ローダーを指定せずに実行できるよう、バイナリを `/usr/bin` ディレクトリにインストールできます。
- モジュール連携: x-cmd の一部モジュールはすでに cosmo バイナリを組み込んでいます。たとえば `x make` や `x qjs` で make と qjs の cosmo バイナリを使えます。

## 使用方法

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | アプリケーション名 |
| `#2` | プログラム引数 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cosmo use](/ja/mod/cosmo/use.md) | 現在のユーザーのグローバル環境にツールをインストールする |
| [x cosmo unuse](/ja/mod/cosmo/unuse.md) | グローバル環境での指定したプログラムの使用を取り消す |
| [x cosmo --install](/ja/mod/cosmo/--install.md) | アプリケーションを指定したディレクトリにインストールする |
| [x cosmo --ape](/ja/mod/cosmo/--ape.md) | APE ローダーの使用と登録 |
| [x cosmo --run](/ja/mod/cosmo/--run.md) | cosmo シリーズの指定したアプリケーションを実行する |
| [x cosmo --add](/ja/mod/cosmo/--add.md) | 指定したアプリケーションをインストールして配備する |
| [x cosmo --ll](/ja/mod/cosmo/--ll.md) | 利用可能なすべてのアプリケーションを一覧表示する |
| [x cosmo --ls](/ja/mod/cosmo/--ls.md) | 対話式でアプリケーションを一覧表示する |
| [x cosmo --which](/ja/mod/cosmo/--which.md) | 指定したアプリケーションのインストールパスを取得する |
| [x cosmo --author](/ja/mod/cosmo/--author.md) | Cosmopolitan の著者に関する詳細情報を表示する |
