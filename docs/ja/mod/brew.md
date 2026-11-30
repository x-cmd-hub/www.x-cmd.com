---
url: /ja/mod/brew.md
---
# x brew

macOS と Linux のパッケージ管理のための強化された Homebrew コマンドラッパー。

パッケージのインストール・一覧表示、

ミラー、プロキシ、アナリティクスの管理のための便利なサブコマンドを提供します。

## 使用例

例: TUI アプリケーションでインストールするソフトウェアを選択

```sh
x brew
```

例: brew で複数のパッケージをインストールする

```sh
x brew install curl wget git
```

例: インストール済みのすべてのパッケージを一覧表示する

```sh
x brew ls
```

例: インストール可能なすべての Homebrew cask を一覧表示する

```sh
x brew lr --casks
```

例: Homebrew 用に清華大学ミラーを設定する

```sh
x brew mirror set tuna
```

例: プライバシー上のリスクを減らすため brew のアナリティクスを無効にする

```sh
x brew analytics off
```
## はじめに



brew モジュールは、コマンドラインでの Homebrew の利用体験を向上させることを目的にしています。Homebrew のダウンロードソースの変更、プロキシの設定、ダウンロードデータの閲覧など、便利な機能を追加で提供しています。



## Homebrew の解析を無効にしてプライバシーを守る



Homebrew は既定で[利用データを収集します](https://docs.brew.sh/Analytics)（ソフトウェアのインストール、アンインストール、更新などの操作データ）。ソフトウェアのインストールと利用の体験をより良く最適化するためです。プライバシーを守るために、この機能を無効にすることをおすすめします。


```bash
x brew a off
```



## 拡張機能


1. `x brew mirror` : Homebrew のミラーソースを管理し、Alibaba、Tsinghua、USTC などのミラー間を切り替える手助けをします。
2. `x brew proxy` : mirror とは異なり、proxy は Homebrew のプロキシを設定するためのものです。グローバルなプロキシや、現在の Shell セッションにのみ有効なプロキシを設定できます。
3. `x brew analytics data` :
   - [Homebrew Formulae](https://formulae.brew.sh/analytics/) のサイトをデータソースとして、Homebrew 公式統計のソフトウェアダウンロード数を取得します。
   - `--json|--csv` などのパラメータで JSON や CSV 形式のデータを出力できます。
   - 既定では x-cmd 専用の csv アプリが TUI 形式で開き、ダウンロード数の多い順に並べたテーブルとしてデータが表示されます。
4. `x brew` | `x brew analytics` : 何も入力しないまま `x brew` や `x brew analytics` を使えば、対話的な UI でインストールしたいアプリを選び、ダウンロード数を閲覧できます。

## 使用方法

```sh
x brew
```