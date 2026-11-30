---
url: /ja/mod/install.md
---
# x install

クロスプラットフォームのインストーラー — ソフトウェアとスキルの検索とインストール。対話式選択、CI/CD 向けの自動ベストマッチ、AI エージェント向けの構造化出力に対応


::: tip x i は x install の省略形であり、機能は完全に同一です。
x i bun は x install bun と同じです。
:::

::: tip 推奨される探索手順：
1. x install --ls — 収録されているすべてのソフトウェアを一覧表示（--tsv 出力にも対応）
2. x install — 引数なしで対話式 fzf UI が開き、すべてのソフトウェアとスキルを検索・閲覧できる
3. x install &lt;software&gt; — そのソフトウェアのすべてのインストール方法を一覧表示し、対話式で選択
4. x install &lt;prefix&gt;/&lt;name&gt; — プレフィックスで選択をスキップ（例: brew/jq、best/bun）
:::

::: tip プレフィックス形式: パッケージマネージャー/ソフトウェア
brew/jq、apt/git、npm/express、pip/httpie、cargo/ripgrep

sys/bun — システムパッケージマネージャー

best/jq — 最適な方法を自動選択

skill/anthropics/pptx — 汎用 skill

clawhub/skill-vetter — clawhub.ai プラットフォームの skill
:::

::: tip 非対話式のインストール（CI、スクリプト）は --best、--sys、--withtool を使用：
x install --best bun — 優先度に基づいて自動で最適な方法を選択

x install --sys bun — システムパッケージマネージャーを使用

x install --withtool brew bun — 指定したパッケージマネージャーを使用

x install --best --priority brew,apt bun — 優先度をカスタマイズ

3 つすべてが、一括インストールと --printcmd（実行せず表示のみ）に対応：

x install --best --printcmd bun vim
:::

::: tip skill/ または clawhub/ プレフィックスでスキルをインストール：
x install skill/anthropics/pptx

x install clawhub/skill-vetter

デフォルトではグローバル環境にインストールされます。バージョン管理やプロジェクトの分離には x skill を使用してください：https://x-cmd.com/mod/skill
:::

::: tip AI エージェント（Claude Code、OpenClaw など）のワークフロー：
1. x install --search &lt;キーワード&gt; — apt、brew、npm、skills.sh、clawhub.ai を横断した集約検索
2. x install --printinfo &lt;software&gt; — 詳細情報とすべてのインストール方法を表示
3. x install --best --printcmd &lt;software&gt; — インストールコマンドをプレビューしてから実行

出力は --json、--tsv、--csv に対応。
:::

::: tip AI エージェント（Claude Code、OpenClaw など）の環境調査：
x install --env — プラットフォーム、アーキテクチャ、ディストリビューション情報を取得

x install --available-tool — 対応するすべてのパッケージマネージャーを一覧表示

x install --available-tool --installed — インストール済みのみ表示

どちらも --json、--tsv、--csv 出力に対応。
:::


## 使用例

対話型 UI を開いてソフトウェアとスキルを検索・閲覧・インストールする

```sh
x install
```

対話式で bun と vim を選択してインストールする

```sh
x install bun vim
```

skill/* または clawhub/* 形式でスキルをインストールする

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

bun のインストール最適な方法を自動選択する

```sh
x install --best bun
```

brew を優先して bun をインストールし、フォールバックとして xpkg を使う

```sh
x install --best --priority brew,xpkg bun
```

brew で vim と bun をインストールする

```sh
x install --withtool brew vim bun
```

bun の最適なインストールコマンドをプレビューする（実行はしない）

```sh
x install --best --printcmd bun
```

brew で bun をインストールするコマンドをプレビューする（実行はしない）

```sh
x install --withtool brew --printcmd bun
```

bun の詳細情報とすべてのインストール方法を表示する

```sh
x install --printinfo bun
```

bun の情報を AI エージェント向けに JSON 形式で出力する

```sh
x install --printinfo --json bun
```

jq の最新のプロジェクトカード（人気度、最近の活動、scorecard）を描画する

```sh
x install --report jq
```

jq のインストール方法とプロジェクトカードをまとめて表示する

```sh
x install --info jq
```

複数のソースを横断してソフトウェアとスキルを検索する

```sh
x install --search ppt
```

現在のシステム環境情報を表示する

```sh
x install --env
```

install モジュールに収録されているすべてのソフトウェアを一覧表示する

```sh
x install --ls
```

現在の環境で対応するすべてのパッケージマネージャーを一覧表示する

```sh
x install --available-tool
```

x install のリソースファイルを更新する

```sh
x install --update
```
## はじめに



install は、ソフトウェアをすばやく導入するためのモジュールです。現在のシステムに合ったソフトウェアのインストールコマンドをすばやく探し、そのコマンドを実行してソフトウェアをインストールできます。

このモジュールはソフトウェアのインストールコマンドを調べる手順を簡単にするものです。複雑なウェブページの中でインストールコマンドを探す必要がなく、ブラウザと開発環境を行き来する手間も減るため、開発に集中できます。



## 主な特徴


1. **シンプルで明快**: ソフトウェアのインストールコマンドと出典を、余計な情報を足さずに直接示します。
2. **高速**: インストールコマンドはネットワークではなく、用意された install リソースパッケージから取得します。そのためネットワークの速度に左右されません。
3. **網羅的**: 指定したソフトウェアについて、可能な限り多くのインストール方法を示し、異なる利用シーンにできるだけ対応します。また install リソースパッケージも定期的に保守・更新されます。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x install --ls](/ja/mod/install/--ls.md) | install モジュールが対応するすべてのソフトウェアを一覧表示する |
| [x install --report](/ja/mod/install/--report.md) | ソフトウェアの最新のプロジェクトカード（人気度、最近の活動、scorecard）を描画する |
| [x install --info](/ja/mod/install/--info.md) | ソフトウェアのインストール手順とプロジェクトカードをまとめて表示する |
| [x install --fzf](/ja/mod/install/--fzf.md) | install モジュールの対話型 fzf UI を有効にする |
| [x install --printinfo](/ja/mod/install/--printinfo.md) | ソフトウェアの詳細情報とすべてのインストール方法を表示する（実行はしない） |
| [x install --printcmd](/ja/mod/install/--printcmd.md) | ソフトウェアのインストールコマンドのみを表示する（実行はしない） |
| [x install --available-tool](/ja/mod/install/--available-tool.md) | 現在の環境で利用できるパッケージマネージャーを問い合わせる |
| [x install --run](/ja/mod/install/--run.md) | インストールコマンドを実行してソフトウェアをインストールする（既定では対話式選択） |
| [x install --best](/ja/mod/install/--best.md) | 優先度に基づいて最適なインストール方法を自動選択する |
| [x install --sys](/ja/mod/install/--sys.md) | システムパッケージマネージャー（brew、apt、dnf、apk など）でインストールする |
| [x install --withtool](/ja/mod/install/--withtool.md) | 指定したパッケージマネージャーでインストールする |
| [x install --search](/ja/mod/install/--search.md) | [実験的機能] 複数のパッケージソースやスキルプラットフォームを横断してソフトウェアとスキルを検索する |
| [x install --env](/ja/mod/install/--env.md) | 現在のシステム環境情報を表示する |
| [x install --update](/ja/mod/install/--update.md) | インデックス情報を更新する |
