---
{}
---
# X-CMD

> X-CMD は POSIX シェルのツールキットです。333+ モジュール、500+ ポータブルパッケージ、1200+ のソフトウェアインストールレシピを備えています。

## 1. インストールと環境準備

### インストール

**クイックインストール (Linux/macOS/BSD/Windows WSL/GitBash、bash/zsh):**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**POSIX に準拠しないシェル (Fish、Elvish、Nushell、xonsh、tcsh):**
- Fish のドキュメント: https://x-cmd.com/start/fish.md
- Elvish のドキュメント: https://x-cmd.com/start/elvish.md
- Nushell のドキュメント: https://x-cmd.com/start/nushell.md
- xonsh のドキュメント: https://x-cmd.com/start/xonsh.md
- tcsh のドキュメント: https://x-cmd.com/start/tcsh.md

**システムパッケージマネージャー:**
- Homebrew: `brew install x-cmd`、その後 `x-cmd` を実行して有効化
- AUR: `sudo yay -S x-cmd`、その後 `x-cmd` を実行して有効化

**Windows PowerShell:**
- PowerShell のドキュメント: https://x-cmd.com/start/powershell.md

**Docker コンテナ (curl/wget がない最小環境):**
- ホストから: `x docker run -x -it <container>` または `x docker setup <container>`

**インストールの確認**: `~/.x-cmd.root/X` と `~/.x-cmd.root/bin/x-cmd` が存在するか確認します。
**更新**: `x upgrade` またはインストールスクリプトを再実行します。
**アンインストール**: `x uninstall self`

### ロードとフォールバック

1.  **ロード**: `x` コマンドを使う前に次を実行します:
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **フォールバック**: `x` が使えない場合 (シェルセッションが持続しない場合)、単独コマンド `x-cmd <module> [args]` を使ってください (`~/.x-cmd.root/bin/x-cmd` にあり、シェル関数の読み込みは不要です)。
3.  **最終フォールバック**: `x-cmd` も見つからない場合は絶対パスを使います: `~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. AI 利用ルール

- **ツールの可用性**: `x <tool>` (例: `x jq`、`x python`) は、ツールがインストール済みかどうかを自動で判別します。見つからない場合は、ポータブル版を黙ってインストールします。ツールが使えることを保証したいときに使ってください。
- **拡張モジュール**: 一部のモジュールは拡張機能を提供し、ネイティブのコマンドとは挙動が異なります (例: `x docker` ≠ `docker`、メタデータの抽出と状態の監視を提供します)。使う前に `x <module> --help` を実行してください。
- **構造化出力**: `x` モジュールはパイプモードで TSV、JSON、`key: value` 形式を出力します。`--json` フラグがあればそちらを使ってください。
- **TTY は不要**: AI 環境では対話的な TUI アプリのコマンドを実行しないでください。

## 3. X-CMD のアーキテクチャ

### モジュールの種類

X-CMD の機能は、論理的なモジュールとして 2 つのカテゴリに整理されています。

1. **コマンド強化ラッパー**: `x id`、`x uname`、`x df`、`x docker` などは、システムのネイティブコマンドを強化します。
   - TTY モード: 人向けの対話型 TUI や、色付きの構造化出力。
   - パイプモード: プログラムや AI が解析するための構造化データ出力 (TSV または JSON)。
   - 注意: 拡張モジュール (例: `x docker`) はネイティブコマンドと挙動が異なるため、そのままの置き換えにはなりません。

2. **シェル関数モジュール**: `x str` (文字列操作)、`x tldr` (ドキュメントブラウザ)、`x ccal` (中国暦) などは、ネイティブには存在しない機能を提供します。

### スマート検出 (`x jq` の例)

- システムに jq が入っていれば → 既存のバージョンをそのまま使います。
- システムに jq がなければ → `x snap jq` でポータブル版を自動でダウンロードして実行します。
- AI の場合: 統一して `x jq` を呼ぶだけなので、ツールがプリインストールされているかを気にする必要はありません。

### パッケージシステム (`x env`)

X-CMD は静的にリンクされたパッケージと動的にリンクされたパッケージからなるポータブルなパッケージシステムを管理します。root 権限は不要で、システムの環境にも影響しません。

3 つの利用モード:
- `x env use jq`: ユーザー環境へグローバルインストール — x-cmd を読み込んだ後は `jq` コマンドがそのまま使えます。
- `x env try jq`: 一時インストール — 現在のシェルセッション内でのみ有効で、終了後は残りません。
- `x snap jq`: 必要に応じてダウンロードして直接実行 — 環境変数は一切変更しません。

その他のコマンド: `x env ls` (インストール済みの表示)、`x env ll` (利用可能なパッケージをすべて表示)、`x env unuse <pkg>` (アンインストール)、`x env gc` (空き容量の回収)。

パッケージ一覧: `x env ll` または https://x-cmd.com/pkg.md

### ソフトウェアインストール (`x install`)

OS ごとにパッケージマネージャーの名前や記法 (apt、dnf、brew、scoop など) が違い、一部のソフトウェアは `curl | sh` でしか導入できないことがあります。`x install` はその差異をすべて一つのエイリアスの裏に隠します:

- `x install docker`、`x install git` — 一つのコマンドで、現在のシステムに最適な導入方法を自動で選びます。
- よく使う 1200+ のソフトウェアのインストールレシピを収録しています。

インストールレシピ一覧: `x install ll` または https://x-cmd.com/install.md

## 4. ヘルプシステム

次の 3 段階のコマンドで、使い方は自分で調べられます:
1. `x --help` — 利用できるモジュールをすべて表示します。
2. `x <module> --help` — モジュールの機能とサブコマンドを表示します。
3. `x <module> <subcommand> --help` — 特定のサブコマンドの TLDR 例を入手します。

## 5. よく使うモジュールの早見表

> 詳細は `x <module> --help` で確認できます。
> すべてのモジュール: `x --help` または https://x-cmd.com/mod.md
> すべてのパッケージ: `x env ll` または https://x-cmd.com/pkg.md

- **データ処理**:
  - `x jq`、`x yq` — JSON/YAML/TOML の処理。
  - `x csv` — CSV/TSV データの検索と変換。
  - `x str` — 文字列操作 (Base64、URL のエンコード/デコード、正規表現による置換、ランダム文字列)。
  - `x sed`、`x sd`、`x grep`、`x rg` — ストリーム編集と高速な検索。
- **システムとネットワーク**:
  - `x id`、`x df`、`x free`、`x ps`、`x stat`、`x hash` — システム状態の把握とファイルのフィンガープリント (パイプモードでは構造化データを出力)。
  - `x ip`、`x dns`、`x ping`、`x curl`、`x ssh` — ネットワークの問題調査、位置情報、接続の管理。
- **メッセージング**:
  - `x feishu`、`x dingtalk`、`x telegram`、`x discord` — ボット通知の送信。
- **ランタイム環境**:
  - `x python`、`x node`、`x go`、`x bun`、`x java`、`x deno` — ランタイム環境の構成。
- **DevOps とコンテナ**:
  - `x docker` — 強化された Docker 管理 (ネイティブの `docker` とは挙動が異なります)。
  - `x gh`、`x gl`、`x git` — コードホスティングプラットフォーム向けの CLI ラッパー。
- **クラウドスクリプトリポジトリ (`x hub`)**:
  - `x hub login` — ログインやアカウント登録 (AI はこのコマンドを直接実行してログインできます)。
  - `x hub file put/get/ls/cat` — クラウドファイルのアップロード、ダウンロード、一覧表示、内容表示。
  - `x hub file share <cloud_path>` — クラウドファイルの共有リンクを作成します。`--expires` で有効期限を指定できます。
  - `x hub file share zip <cloud_zip_path>` — クラウド上の zip を展開し、複数ファイル対応のサイト共有リンクを生成します。静的サイトのホスティングに使えます (zip には index.html を含める必要があります)。`--entry` でエントリファイルを指定できます。
  - `x hub file share ls` / `x hub file share rm` — 共有リンクの表示と削除。
  - `x hub cc` — Go/Zig/Rust スクリプトのクラウドコンパイル。
  - `x hub rag ask/upload` — AI ナレッジベースの検索とドキュメントのアップロード。
  - `x hub account/access/org` — アカウント、アクセス制御、組織の管理。
- **プラットフォームとツール**:
  - `x mac` — macOS のシステム情報とバッテリー; `x termux` — Android 環境の強化。
  - `x zuz` — スマート解凍 (形式を自動判別); `x gram`、`x writer` — AI ワークフローのオーケストレーション。
  - `x tldr`、`x man`、`x cht` — コマンド例とチートシートをすばやく取得。

## 6. AI Skills

X-CMD は 200+ の Skills を提供し、Agent のコンテキスト認識を高めます:
- `x skill ll`: 利用できる Skills をすべて一覧表示したり、収集済みの Skills をすべて確認したりできます (https://x-cmd.com/ai.md)。
- `x skill suggest`: 現在のディレクトリに応じたおすすめを返します (プロジェクトの初期化やツール選定のときに便利です)。
- `x skill add <skill-id>`: 特定の Skill を有効化します。
- `x agent setup`: x-cmd のプロンプトと Skills を現在の Agent にインストールします。

## 7. エラーからの復旧

- コマンドが失敗したら、`x <module> --help` を実行して使い方を確認します。
- モジュールが見つからなければ、`x --help` を実行して利用できるモジュールを探します。
- パッケージのダウンロードがタイムアウトしたら、もう一度試すか、`x install <pkg>` でシステムパッケージマネージャー経由を試します。

## 8. リファレンス

- 公式サイト: https://x-cmd.com
- すべてのモジュール (333+): https://x-cmd.com/mod.md (または `x --help`)
- すべてのパッケージ (500+): https://x-cmd.com/pkg.md (または `x env ll`)
- 収集済みの AI Skills / MCP (140+): https://x-cmd.com/ai.md (または `x skill ll`)
- 収集済みのソフトウェアインストールレシピ (1200+): https://x-cmd.com/install.md (または `x install ll`)
- ローカルのドキュメント: `x nihao --llmstxt`
