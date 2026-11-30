---
url: /ja/mod/eget.md
---
# x eget

GitHub/GitLab/Codeberg の Release からビルド済みバイナリをダウンロードしてインストール（zyedidia/eget に着想）。`x eget use <name>` は ~/.local/bin へワンステップでインストールし、著名なプロジェクトでは素の名前（例: `x eget use jq`）を x install データベースがソースリポジトリへ自動補完します。GitHub ダウンロードの高速化に GHPROXY に対応し、ダウンロードが遅い場合は自動的に x-cmd の eget ホストへ切り替えます（中国地域でも利用可能）。


::: tip
純シェルによる再実装で、zyedidia/eget CLI と 100% 互換（現在非アクティブ）。MIT License。
:::

::: tip
推奨: `x eget use [owner/]<repo>` — 公式 Release からダウンロードして ~/.local/bin にインストールします（x-cmd が ~/.local/bin を PATH に自動追加します）。
:::

::: tip 素の名字による補完（例: `x eget use jq` → jqlang/jq）は x install データベースが支えています。
このデータベースはよく使うプロジェクト名をソースリポジトリに対応させるためだけに存在し、**プロジェクト自体の推奨でもセキュリティ審査でもありません**。インストール前に信頼性を自分で判断してください。

https://x-cmd.com/install を参照するか、`x i` で対話的に一覧できます。

プロジェクト作者でデータベースへの掲載を希望する場合は https://x-cmd.com/install/submit を参照してください。
:::

::: tip 複数 forge 対応: GitHub、GitLab、Codeberg。gh:/gl:/cb: の短縮名で指定します。
例: x eget gl:owner/repo は GitLab からダウンロードします。Gitee は非対応（ログインが必要）です。
:::

::: tip
x eget は作者のリポジトリから直接ダウンロードします。すべてのバージョンを必要なときに取得できます。x pkg は x-cmd が curated する安定版チャンネルで、検証済みのリリースのみを提供します。
:::

::: tip
開発者は命名規則に従ってパッケージを Release に公開し、ユーザーは x eget ですぐにダウンロード、x eget snap ですぐに実行できます。
:::

::: tip ダウンロードで速度に問題が発生した場合（特に中国地域）、x-cmd は自動的に
自身の eget ホスト経由に切り替え、ダウンロードを完了させます — 設定項目ではなく機能なので、何も設定する必要がなく、どのネットワークでも `x eget`

がそのまま動きます。切り替え理由はログに記されます（例: `stalled (connection too slow)`）。

--no-mirror で無効化できます。
:::

::: tip 独自の ghproxy を使うか、上で説明した x-cmd の eget ホストを使うかに関わらず、asset のダウンロードだけが切り替えられます。
api.github.com は常に直接接続のままです。GitHub のダウンロードは既定で SHA-256 検証され、digest は

どのホスティングも経由せず api.github.com から直接取得されるため、チェックサムは信頼できるままで、

ホスティングされた asset を検証でき、ダウンロードの完全性と安全性を保証します。GitLab / Codeberg の release API には

digest フィールドがないため、これらの経路は黙って検証をスキップします。無効化するには --no-verify を使います。
:::

::: tip api.github.com のレート制限（未認証時 60 req/hr）をどう回避するか。トークンの連鎖: `EGET_GITHUB_TOKEN` → `GITHUB_TOKEN`
→ `GH_TOKEN` → `gh auth token` — `gh` CLI を設定済みのユーザーは環境変数のエクスポートなしに、自動的に 5000/hr の認証済み枠を使います。

トークンが利用できない場合（または認証ありでも制限되는場合）は、GitHub のリリースページの HTML

（`expanded_assets/<tag>`）を解析して asset リンクを取得します — この経路はほとんど制限されません。実際CLUDINGorsch に制限に当たることはほとんどありません。

CI / コンプライアンス用途では、`EGET_NO_GH_AUTH_TOKEN=1` を設定して `gh auth token` の自動参照を無効にしてください — 明示的な環境変数のみが尊重されます。
:::

::: info 環境変数 `___X_CMD_GHPROXY_ENDPOINT`：GitHub の遅いダウンロードをプロキシ経由にルーティングします。対象は github.com の asset ダウンロードのみで、api.github.com と他の forge (gitlab / codeberg) には影響しません。
endpoint の形式は 2 種類あり、自動的に判別されます:
  - prefix:  `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com"`         =&gt; https://your-proxy.example.com/https://github.com/...
  - replace: `___X_CMD_GHPROXY_ENDPOINT="https://your-proxy.example.com/github.com"` =&gt; https://your-proxy.example.com/github.com/...

末尾のスラッシュは正規化されます。設定すると `x eget` と `x eget snap` の両方に適用され、ダウンロードログに `Using GHPROXY: ...` が表示されます。
:::


## 使用例

~/.local/bin にインストールする（推奨）

```sh
x eget use fzf
```

use でインストールしたバイナリを削除する

```sh
x eget unuse fzf
```

すぐにダウンロードして実行、PATH へのインストールなし（npx のように）

```sh
x eget snap fzf -- --version
```

x install が収録する eget インストール可能なパッケージをすべて一覧する（約 800+）

```sh
x eget ls
```

あるリポジトリのすべてのリリースを一覧する

```sh
x eget ls fzf
```

オリジナルの eget: 既定のバイナリをカレントディレクトリにダウンロード

```sh
x eget BurntSushi/ripgrep
```

オリジナルの eget: 指定したディレクトリにダウンロード

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

オリジナルの eget: 指定したバージョンをダウンロード

```sh
x eget --tag v2.42.1 cli/cli
```

オリジナルの eget: クロスプラットフォームダウンロード

```sh
x eget --system linux/amd64 cli/cli
```

オリジナルの eget: URL 経由でダウンロード

```sh
x eget https://github.com/x-cmd-build/rumdl/releases/tag/0.1.25
```

オリジナルの eget: 短縮名で GitLab からダウンロード

```sh
x eget gl:owner/repo
```

パイプから release JSON を読み、各 asset に fit ラベルを付ける

```sh
< release.json x eget classify --tsv
```

asset の JSON をそのまま classify に渡す。sha256/sig を付けた fit リストが得られる

```sh
x eget asset owner/repo --json | x eget classify --json
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x eget download](/ja/mod/eget/download.md) | バイナリをダウンロードしてインストール — 既定の動作。サブコマンドは省略できます（`x eget <repo>`） |
| [x eget snap](/ja/mod/eget/snap.md) | PATH にインストールせずに即座にダウンロードして実行する; npx のように |
| [x eget use](/ja/mod/eget/use.md) | バイナリを ~/.local/bin にインストールする |
| [x eget unuse](/ja/mod/eget/unuse.md) | use でインストールしたバイナリを削除する |
| [x eget usels](/ja/mod/eget/usels.md) | use でインストールしたすべての記録（owner/repo とバイナリ名）を一覧表示する。ヘッダー付き TSV |
| [x eget upgrade](/ja/mod/eget/upgrade.md) | use でインストールしたバイナリを最新リリースに更新する（スナップキャッシュがあるため、'use' を繰り返しても自動更新されません） |
| [x eget which](/ja/mod/eget/which.md) | スナップキャッシュされたバイナリのフルパスを調べる（展開もダウンロードもせず、キャッシュされたパスのみ返す） |
| [x eget ls](/ja/mod/eget/ls.md) | 引数なしの場合は x install データベースから eget で導入可能なすべてのパッケージを一覧表示し、レポジトリを指定した場合はそのリリースまたは特定のリリースの成果物を一覧表示する |
| [x eget fit](/ja/mod/eget/fit.md) | スロットごとの最適なアセットへのルーティング (platform/* + runtime/*) |
| [x eget assetfit](/ja/mod/eget/assetfit.md) | アセット単位の表示 — 各アセットに fit ラベルを付与する |
| [x eget lsasset](/ja/mod/eget/lsasset.md) | リリースのアセットを統一された JSON として出力する（アセット選択パイプラインなし） |
| [x eget resolve](/ja/mod/eget/resolve.md) | ダウンロードせずに最適なアセットを判定する |
| [x eget lsassetmap](/ja/mod/eget/lsassetmap.md) | 各プラットフォームの最良候補を TSV で出力する（独立した診断で、ダウンロード選択には影響しない） |
| [x eget extract](/ja/mod/eget/extract.md) | ローカルアーカイブからバイナリを取り出す |
| [x eget cache](/ja/mod/eget/cache.md) | eget のキャッシュをまとめて管理（生アーカイブ＋展開済み snap バイナリ） |
| [x eget rate](/ja/mod/eget/rate.md) | GitHub API のレート制限を表示 |
| [x eget html](/ja/mod/eget/html.md) | GitHub リリースページの HTML を解析してリリース情報を取得（API がレート制限されたときのフォールバック） |
| [x eget detect-test](/ja/mod/eget/detect-test.md) | 詳細出力でスコアリングアルゴリズムを実行（ダウンロードなし） |
| [x eget detect-scoring2](/ja/mod/eget/detect-scoring2.md) | BISCORING（双方向クロスプラットフォームスコアリング）を実行 — 対象プラットフォーム向けに設計されたアセットのみを数え、硬い競合のフォールバックは拒否する |
| [x eget detect-orig](/ja/mod/eget/detect-orig.md) | オリジナルの tier matching アルゴリズム（zyedidia/eget 風）を実行、ダウンロードなし |
| [x eget parse](/ja/mod/eget/parse.md) | stdin から生のリリース JSON を読み、asset ごとの行を出力する（stdin 専用のオペレーター） |
| [x eget classify](/ja/mod/eget/classify.md) | stdin からリリース JSON を読み、各 asset に fit ラベルを付ける（stdin 専用のオペレーター） |
