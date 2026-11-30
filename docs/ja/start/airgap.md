---
url: /ja/start/airgap.md
---

# エアギャップ環境でのインストール

インターネットのない環境で x-cmd をインストールする方法は 2 つあります:

- **方法 1**: SSH ワンクリック展開 (外側のマシンには x-cmd がインストール済み)
- **方法 2**: 手動インストールパッケージ (外側のマシンには x-cmd が未インストール)

## 方法 1: SSH ワンクリック展開

すでに x-cmd を使っているなら、これが最短の方法です。

::::ol
:::li 展開コマンドを実行する
外側のマシンから内側のターゲットへプッシュします:

```bash
x ssh setup user@hostname
```

自動で次の処理が行われます: x-cmd のコードをパッケージ化 → SSH/SCP でアップロード → インストールを実行 → 起動時の読み込みを設定。
:::

:::li インストールの確認
対象マシンに SSH でログインして確認します:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip 前提条件
- 外側のマシンに x-cmd がインストールされている
- 対象マシンに SSH でログインできる
- 転送されるのはコードだけで、カスタム設定は **含まれない**
:::

## 方法 2: 手動インストールパッケージ

まだ x-cmd を使っていない場合や、内側のマシンに SSH で入れない場合はインストールパッケージを使います。

::::ol
:::li ダウンロードして転送し、インストールする
外側のマシンでダウンロードし、内側へ転送してインストールします:

```bash
# 1. 外側のマシンでダウンロード
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. latest.tgz を内側のマシンにコピーしてから展開してインストール
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li インストールの確認
シェルの設定を再読み込みします:

```bash
source ~/.bashrc
x version
```
:::
::::

## 比較

| 観点 | 方法 1: SSH 展開 | 方法 2: 手動パッケージ |
|--------|-------------------------|--------------------------|
| 前提 | 外側のマシンに x-cmd が **ある** | 外側のマシンに x-cmd は **不要** |
| ネットワーク | SSH が必要 | 完全オフライン |
| 手順 | コマンド 1 つ | ダウンロード → 転送 → 展開 → インストール |
| 用途 | SSH でアクセスできる内側のマシン | 完全に隔離された環境 |

## インストール後に使える機能

以下の機能は完全にオフラインで動作します:

::::ul
:::li シェルの操作性
[theme](/ja/mod/theme.md) のカスタマイズ、スマートな Tab 補完、構文ハイライト、強化された履歴、素早いディレクトリ移動
:::

:::li ファイルとシステムツール
強化されたファイル一覧 ([ls](/ja/mod/ls.md))、パス操作 ([path](/ja/mod/path.md))、プロセス一覧 ([ps](/ja/mod/ps.md))、ディスク使用量 ([df](/ja/mod/df.md))
:::

:::li 開発ツール
Git の強化 ([git](/ja/mod/git.md))、Git の設定 ([gitconfig](/ja/mod/gitconfig.md))、Git フック ([githook](/ja/mod/githook.md))、Docker のショートカット ([docker](/ja/mod/docker.md))
:::

:::li AI とローカル LLM
ローカル LLM フレームワークのサポート ([llmf](/ja/mod/llmf.md)) — ローカルに配置したオープンソースモデルを呼び出します
:::
::::

:::warning 制限される機能
次の機能にはインターネット接続が必要です:
- パッケージのインストール ([env](/ja/mod/env.md), [install](/ja/mod/install.md))
:::

## さらに読む

- [モジュール入門](/ja/mod/get-started.md) — x-cmd のモジュールについて学ぶ
- [theme モジュール](/ja/mod/theme.md) — ターミナルの外観を設定する
- [llmf モジュール](/ja/mod/llmf.md) — ローカル LLM フレームワークのサポート
