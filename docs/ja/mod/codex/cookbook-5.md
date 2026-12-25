---
url: /ja/mod/codex/cookbook-5.md
---

# `x codex doubao` - ChatGPT アカウント不要で Codex を火山方舟 Coding Plan に接続する

`x codex doubao` は火山方舟 Coding Plan で Codex を起動します。ChatGPT アカウントは不要で、`~/.codex/config.toml` も変更しません。

## クイックスタート

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
x codex doubao
```

キーをまだ持っていない場合は、先に[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) を契約し、[API キー管理ページ](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) でキーを作成します。購入後すぐに利用でき、別途モデルや推論エンドポイントを作る必要はありません。保存するのは Coding Plan のサブスクリプションキーである `codingapikey` であり、通常の従量課金キー `apikey` ではありません。

初回実行時には、必要に応じて x-cmd が Codex を自動的にインストールします。会話、コマンド承認、サンドボックスポリシーはネイティブの Codex と同じです。

キーを設定ファイルに保存したくない場合は、環境変数で渡すこともできます。

```bash
export DOUBAO_API_KEY="<your Coding Plan API key>"
x codex doubao
```

対話形式で設定するには、`x doubao init` を実行し、キー、モデル、プロキシを入力します。

既定のモデルは `doubao-seed-evolving` で、リクエストは Coding Plan 専用の Responses API エンドポイントを通ります。

## モデルを切り替える

プランには複数の主要なコーディングモデルが含まれており、いつでも切り替えられます。

| モデル | 位置づけ |
|------|------|
| `doubao-seed-evolving` | デフォルト。タスクごとにモデルを自動選択する Auto ルーティング |
| `doubao-seed-2.1-pro` | Doubao のフラッグシップコーディングモデル |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 軽量・高速、日常的なタスク向け |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | DeepSeek V4 シリーズ |
| `glm-5.3` / `glm-5.3-flash` | 智譜 GLM シリーズ |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi シリーズ |

doubao モジュールの `model` 設定を変更するだけで切り替えられます。

```bash
x doubao --cfg model=deepseek-v4-pro
```

キーを入力し直す必要はなく、次回 `x codex doubao` を実行したときに反映されます。現在保存されている設定を確認するには次を実行します。

```bash
x doubao --cfg cat
```

## Codex に追加の引数を渡す

`x codex doubao` の後ろに指定した引数は、そのまま `codex` コマンドに渡されます。そのため、普段使っている Codex のオプションもそのまま利用できます。

```bash
# フルオートモード: コマンドが失敗したときだけ承認を求める
x codex doubao --full-auto

# 単一タスクを非対話で実行する
x codex doubao exec "このリポジトリのユーティリティ関数に単体テストを追加して"
```

## よくある質問（FAQ）

:::details 火山方舟 Coding Plan とは何ですか？ {open}

Volcano Engine のサブスクリプションサービスです。固定の月額で、トークンごとの従量課金ではなく大容量の利用枠が得られます。Doubao Seed、DeepSeek、GLM、Kimi など複数の主要モデルを OpenAI Responses プロトコル互換の専用エンドポイント経由で利用できるため、Codex CLI を改造なしで接続できます。
:::

:::details なぜ `apikey` ではなく `codingapikey` なのですか？ {open}

火山方舟には独立した 2 種類の認証情報があります。`apikey` は従量課金エンドポイント `https://ark.cn-beijing.volces.com/api/v3` 用の通常の API キーです。`codingapikey` は専用エンドポイント `https://ark.cn-beijing.volces.com/api/coding/v3` を使う Coding Plan のサブスクリプションキーで、消費はプランの枠から差し引かれます。`x codex doubao` が読み取るのは `codingapikey` で、通常のキーでは認証に失敗します。
:::

:::details デフォルトモデルは何ですか？切り替え方法は？ {open}

デフォルトは `doubao-seed-evolving` で、タスクに応じて適切な配下モデルへ振り分ける Ark の Auto モデルです。切り替えるには `x doubao --cfg model=<model>` を実行します（例: `x doubao --cfg model=deepseek-v4-pro`）。次回の `x codex doubao` 起動時に反映されます。
:::

:::details ChatGPT アカウントは必要ですか？中国国内からそのまま使えますか？ {open}

ChatGPT アカウントは不要です。`x codex doubao` は起動時に API キー認証を強制するため、Coding Plan のキーがあれば利用できます。エンドポイント `ark.cn-beijing.volces.com` は Volcano Engine の北京リージョンで稼働しており、プロキシなしで直接接続できます。
:::

:::details 起動後の認証エラーはどう調べればいいですか？ {open}

まず `x doubao --cfg cat` を実行し、`codingapikey` と `model` が正しく保存されているか確認します。次に、そのキーのアカウントで Coding Plan が有効になっているか確認してください。通常の従量課金キーはプランのエンドポイントを使えません。最後に、エンドポイントがプラン枠を消費しない `https://ark.cn-beijing.volces.com/api/v3` に変更されていないか確認します。
:::

:::details `x codex doubao` と `x codex ds` の違いは何ですか？ {open}

`x codex ds` は DeepSeek の公式 API（`api.deepseek.com`）に接続し、料金は DeepSeek アカウントから発生します。`x codex doubao` は火山方舟 Coding Plan に接続し、消費はサブスクリプション枠から差し引かれます。同じプランで GLM や Kimi など他のモデルも使えます。どちらも `--config` による起動時の上書きで動作し、互いに影響しません。
:::

:::details 手動で `config.toml` を編集する方法と何が違いますか？ {open}

[公式ドキュメント](https://www.volcengine.com/docs/82379/2556056)の手動手順では、`model_provider`、`base_url`、`wire_api` などを `~/.codex/config.toml` に書き込む必要があり、ChatGPT や DeepSeek に戻すときもファイルを編集し直す必要があります。`x codex doubao` は `--config` を使い、Coding Plan のエンドポイント、モデル、`DOUBAO_API_KEY` をその起動に限って注入します。Codex のグローバル設定には影響せず、`x codex` や [`x codex ds`](/ja/mod/codex/cookbook-2.md) と共存できます。
:::
