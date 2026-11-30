---
url: /ja/mod/hub/cookbook-3.md
---

# x hub をセルフホスティングする

hub は [x-cmd](https://x-cmd.com) のクラウド同期・共有サービスです。x-cmd は **セルフホスティングパッケージ** を用意しています。x-hub のバックエンドとフロントエンドを自分の Cloudflare アカウントにデプロイすれば、データはすべて自分の CF アカウントの中 (D1 / R2 / KV) に残ります。

::: info セルフホスティングの利点
- **フリープランで十分**: Cloudflare のフリープランと R2 の無料枠 (10 GB ストレージ) で、個人や小さなチームの日常利用は十分まかなえる
- **データは自分のアカウントのまま**: すべてのリソースは自分の CF アカウント配下に作られ、ダッシュボードからいつでも確認し管理できる
:::

## 1. 前提条件

::::ol
:::li Cloudflare アカウントを持っている
フリープランで十分です。持っていない場合は [dash.cloudflare.com](https://dash.cloudflare.com) で Cloudflare アカウントを登録してください。
:::

:::li R2 ストレージを有効にする (初回のみ、1 分程度)
hub はファイルを R2 に保存するので、新しいアカウントでは一度有効化する必要があります。一度有効化すれば以後は気にする必要はありません:

1. [dash.cloudflare.com](https://dash.cloudflare.com) にログインし、左のサイドバーから **Storage & Databases → R2 Object Storage** を開く
2. 画面の説明に従って有効化する。— **無料枠には 10 GB のストレージと月間 100 万回の Class A 操作が含まれ、個人利用には十分すぎる**
:::
::::

## 2. クイックスタート

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip スクリプトを先に確認したい、またはダウンロードでつまずいている場合
プラットフォーム用のパッケージ (`vX.Y.Z_<os>_<arch>.tar.gz`) を [Releases](https://github.com/x-cmd-hub/x-hub/releases) から取得し、展開して `bash deploy.sh` を実行してください。以降の流れは同じです。
:::

## 3. デプロイ後の確認

```bash
# バックエンドのヘルスチェック (デプロイ完了時に URL が表示される)
curl https://<worker-url>/ping
# {"ping":"pong"} が返れば OK

# フロントエンド: デプロイの最後に表示された Pages の URL をブラウザで開く
```

両方のチェックに通ればデプロイは完了です。必要に応じて残りのセクションを読んでください。

## ブラウザを開いてログインできない場合 (コンテナ / サーバー)

通常のデプロイではブラウザが開き、Cloudflare にログインして認可します。コンテナ / VM / サーバーにはブラウザがないため、代わりに **API トークン** を使います。

::::ol
:::li トークン管理ページを開く
[dash.cloudflare.com](https://dash.cloudflare.com) にログイン → 左のサイドバー **Manage Account → Account API Tokens** → 右上の **Create Token**
:::

:::li カスタムトークンを作成する
上部のテンプレート一覧は読み飛ばし、下へスクロールして **Create Custom Token → Get started** を選び、トークンに名前を付けます (例: `x-hub-deploy`)。
:::

:::li 権限を設定する
一番簡単なのは **Read/Write all resources** を選ぶ方法です (読み書きのフルアクセス)。トークンは一時的なものなので、デプロイが終わったら削除してください (下記の注意書きを参照)。
:::

:::li トークンを生成して使う
トークンを作成したら、API トークンをコピーします (表示されるのは一度だけです)。その後、コンテナ / VM で次のように実行します:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details 上級者向け: 最小権限での設定
フルアクセス権を与えたくない場合は、Permissions セクションで次の表の行を 1 つずつ追加してください (最後の行は独自ドメインを使う場合のみ必要です):

| # | 範囲 | リソース | アクション |
|---|-------|----------|--------|
| 1 | Account | Workers Scripts | Edit |
| 2 | Account | Workers KV Storage | Edit |
| 3 | Account | Workers R2 Storage | Edit |
| 4 | Account | D1 | Edit |
| 5 | Account | Pages | Edit |
| 6 (optional) | Zone | Workers Routes | Edit |

どれかの行が欠けると、該当するステップで権限エラーになります (D1 がなければデータベースがない、という具合です)。
:::

::: warning
漏れたトークンは、漏れたアカウント権限と同じ扱いです。使い終わったらトークン管理ページでロール (再発行) するか削除してください。
:::

## 4. カスタム設定

デプロイする前に、パッケージ内の `deploy.conf` を編集します (反映するには `bash deploy.sh` を再実行してください):

| オプション | 既定値 | 説明 |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | バックエンドの Worker サービス名 (英小文字・数字・ハイフン) |
| `SHARE_DOMAIN` | 空 | Cloudflare でホストするルートドメイン。空のまま = デプロイ時にプロンプトで入力 |
| `PAGES_PROJECT` | 空 | フロントエンドの Pages プロジェクト名。空のまま = デプロイ時にプロンプトで入力 (既定値は `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | ユーザーあたりの月間トラフィック上限 (1 GB) |
| `R2_BUCKET` | `x-hub-files` | R2 バケット名 (同名のバケットがあれば再利用) |
| `D1_NAME` | `x-hub-db` | D1 データベース名 (同名のデータベースがあれば再利用) |

### ドメインについて (SHARE_DOMAIN)

**ドメインを設定する理由**: 影響を受けるのは **サブドメイン共有** という機能だけです。設定すると、すべてのユーザーが `username.your-domain` (例: `alice.example.com`) に自分用の共有ページを持つようになります。そのためには Worker に `*.domain` のワイルドカードルートを紐付ける必要があり、Cloudflare でホストされたドメインでのみ機能します。`workers.dev` は対応していません。独自ドメインがあればアドレスもきれいになり (`api.domain` / `hub.domain`)、`workers.dev` / `pages.dev` のような公開ドメインへの依存がなくなります (一部のネットワークではブロックされています)。

**ドメインなしの場合**: すべて正常に動きます。バックエンドは `<worker>.workers.dev`、フロントエンドは `<project>.pages.dev` で動き、同期、ファイル、`/s/:id` によるパス共有、その他すべての主要機能が問題なく使えます。サブドメイン共有だけが使えません。後からドメインを買った場合は、Cloudflare でホストして `SHARE_DOMAIN` を設定し、`bash deploy.sh` を再実行すれば有効になります。

**ドメインありの場合**: まずドメインを Cloudflare でホストします (ダッシュボード → Add a Site を選び、レジストラのネームサーバーを CF が指定したものへ向けます)、次に `SHARE_DOMAIN` にルートドメインを設定します。デプロイスクリプトがワイルドカードルートとサブドメインのアドレスを自動で設定します。

## 5. アップグレード

新しいパッケージを [Releases](https://github.com/x-cmd-hub/x-hub/releases) からダウンロードして展開し、新しいディレクトリでデプロイを再実行します:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # 既存の Worker が検出されたら "update code" を選びます。データはすべて保持されます
```

新しいディレクトリに古い設定がない場合も問題ありません。スクリプトが自分のアカウント内の既存のデプロイを自動で探し、すべてのリソースを再利用します。

## 6. FAQ

:::details フロントエンドで CORS エラーが出る {open}
デプロイディレクトリの `wrangler.toml` にある `ALLOWED_ORIGINS` にフロントエンドのドメインが含まれているか確認してください。含まれていなければ追加して `bash deploy.sh` を再実行します。
:::

:::details メール認証リンクが 404 を返す {open}
`grep FRONT_END_URL wrangler.toml` を実行し、値が `https://<pages-project>.pages.dev` (フロントエンドのアドレスであり、API のアドレスではありません) になっているか確認します。間違っていれば修正して `bash deploy.sh` を再実行します。
:::

:::details R2 エラー 10042 / R2 の有効化 {open}
CF アカウントで R2 がまだ有効になっていません。ダッシュボード → R2 Object Storage → 有効化、そしてデプロイスクリプトを再実行します。
:::

## サポートとフィードバック

- 問題の報告: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- もっと詳しいドキュメントはデプロイパッケージ内の `deploy/docs/` と `docs/` にあります
