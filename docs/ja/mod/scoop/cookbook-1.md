---
url: /ja/mod/scoop/cookbook-1.md
---

# x scoop - 拡張された Scoop の利用体験

## はじめに

`x scoop` は Scoop を基盤とした Windows 向けのパッケージ管理ツールです。Scoop 自体は Linux の apt や yum に近い強力なパッケージマネージャーですが、`x scoop` はそれをさらに改善し、より扱いやすく効率的なものにしています。

## 主な機能

::::ul
:::li 自動ダウンロード
`x scoop` は Scoop のインストール、更新、アンインストールの手順を合理化し、ターミナルを切り替える手間を省きます
:::

:::li 効率の向上
`scoop-search` を統合し、ソフトウェア検索の速度を大幅に改善して利用体験を大きく向上させます
:::

:::li ミラー設定
国内ミラー (Gitee など) をワンクリックで設定し、ダウンロード速度を上げます。特に中国本土のユーザーには有効です
:::

:::li 強力な補完
コマンド入力を速めるためのスマートなコマンド補完を提供します
:::

:::li プロキシ対応
ネットワーク制限を回避するためのプロキシを，容易に設定して利用できます
:::

:::li 豊富なサブコマンド
`x scoop qs` (クイック検索)、`x scoop ls` (インストール済みアプリのリスト)、`x scoop config` (設定管理) など、豊富なサブコマンドを提供します
:::

:::li DuckDuckGo 検索との連携
DuckDuckGo を使って Scoop に関する資料を容易に検索できます
:::

:::li AI による検索の高速化
AI モジュールと連携し、検索結果の要約と絞り込みを行って、より的確な情報を提供します
:::
::::

## クイックスタート

### インストール

まず Scoop をインストールする必要があります。具体的な手順は Scoop の公式ドキュメントを参照してください。インストールが終われば `x scoop` を使い始められます。

### 基本的な使い方

よく使う `x scoop` コマンドをいくつか挙げます:

::::ul
:::li ソフトウェアをインストール
`x scoop install <package>` 例: `x scoop install 7zip`
:::

:::li ソフトウェアを更新
`x scoop update <package>`、または `x scoop update` ですべてのソフトウェアを更新します
:::

:::li ソフトウェアをアンインストール
`x scoop uninstall <package>`
:::

:::li インストール済みの一覧
`x scoop ls` または `x scoop list`
:::

:::li ソフトウェアを検索
`x scoop search <keyword>`、あるいは高速な `x scoop qs <keyword>`
:::

:::li ソフトウェア情報の表示
`x scoop info <package>`
:::

:::li インストールできるソフトウェアをすべて一覧する
`x scoop la`
:::

:::li ミラーの管理
`x scoop mirror set gitee` (Gitee ミラーを設定)
:::

:::li プロキシの設定
`x scoop config proxy http://your_proxy:port`
:::

:::li aria2 の有効化/無効化
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li DuckDuckGo 検索を使う
`x scoop : <keyword>` (例: `x scoop : 7zip`)
:::

:::li AI による検索を使う
`x scoop :: <keyword>` (例: `x scoop :: bucket`)
:::
::::

### 高度な使い方

#### 設定ファイルを使う

`x scoop` は設定ファイルに対応しています。`x scoop config` コマンドでプロキシやミラーなどの設定を管理できます。

#### 異なる Bucket を使う

Scoop は複数の Bucket (ソフトウェアソース) に対応しています。`x scoop bucket add <bucket>` で新しい Bucket を追加し、その中のソフトウェアをインストールできます。たとえば: `x scoop bucket add extras`

#### ネイティブの Scoop コマンドを実行する

ネイティブの Scoop コマンドを実行したい場合は `x scoop -- <scoop command>` を使ってください。たとえば: `x scoop -- bucket list`

## 使用例

::::ul
:::li Gitee ミラーを使って 7zip をインストール
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li プロキシを使ってソフトウェアをインストール
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li VSCode をクイック検索
```bash
x scoop qs vscode
```
:::

:::li DuckDuckGo で Scoop の Bucket を検索
```bash
x scoop : bucket
```
:::

:::li AI で Scoop の Bucket 情報を要約
```bash
x scoop :: bucket
```
:::
::::

## まとめ

`x scoop` は Scoop の使い方を大きく簡素化し、多数の追加機能を提供して、効率と利用体験を向上させます。初心者でも熟練者でも、その恩恵を受けることができます。詳しくは [x-cmd 公式サイト](https://x-cmd.com) をご覧ください。
