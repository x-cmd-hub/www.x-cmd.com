---
url: /ja/mod/claude/cookbook-12.md
---

# Claude Code を火山方舟 Coding Plan に接続する

[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) は、ByteDance のクラウド部門である Volcano Engine が提供するサブスクリプション型の AI コーディングプランです。固定の月額で大容量のリクエスト枠が利用でき（公式には Claude Pro に含まれる枠の数倍）、Claude Code、Cursor、Cline など主要なコーディングツールに対応しています。

`x claude doubao` はエンドポイント、キー、モデルの設定をあらかじめまとめています。Anthropic アカウントは不要で、`~/.claude/settings.json` を手動で編集する必要もありません。コマンド 1 つで Claude Code をプラン経由で起動できます。

## クイックスタート

### ステップ 1: Coding Plan を契約して API キーを取得する

::::ol
:::li Coding Plan を契約する
[火山方舟 Coding Plan](https://www.volcengine.com/activity/codingplan) のページを開いてプランを契約します（Lite プランは期間限定で 9.9 元から）。
:::

:::li API キーを作成する
[火山方舟 API キー管理ページ](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey) でキーを作成します。キーは **Coding Plan** が有効なアカウントのものを使用してください。
:::
::::

### ステップ 2: API キーを設定する

Coding Plan は専用の設定キー `codingapikey` を使います（従量課金用の `apikey` とは別です）。

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
```

対話型ウィザードでまとめて設定することもできます。

```bash
x doubao init
```

### ステップ 3: Claude Code を起動する

```bash
x claude doubao
```

これだけです。以降の会話、ツール呼び出し、サブエージェントのタスクはすべて火山方舟 Coding Plan 経由で実行され、操作感は通常の Claude Code と変わりません。

## モデルを切り替える

プランで使えるのは Doubao モデルだけではありません。1 つのサブスクリプションで主要なコーディングモデルを切り替えられます。

| モデル | 位置づけ |
|------|------|
| `doubao-seed-evolving` | デフォルト。タスクごとにモデルを自動選択する Auto ルーティング |
| `doubao-seed-2.1-pro` | Doubao のフラッグシップコーディングモデル |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | 軽量・高速、日常的なタスク向け |
| `deepseek-v4-pro` / `deepseek-v4-flash` | DeepSeek V4 シリーズ |
| `glm-5.3` / `glm-5.3-flash` | 智譜 GLM シリーズ |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi シリーズ |

doubao モジュールの model 設定を変更します。

```bash
x doubao --cfg model=deepseek-v4-pro
```

次回 `x claude doubao` を実行したときに反映されます。キーを入力し直す必要はありません。

## デフォルトモデルにする

素の `claude` コマンドでも火山方舟を使いたい場合は、次を実行します。

```bash
x claude use doubao
```

設定は `~/.claude/settings.json` に書き込まれ、以降 Claude Code を起動するたびに自動で Coding Plan が使われます。公式の Anthropic API に戻すには `x claude unuse` を実行してください。

## よくある質問（FAQ）

### Q: 火山方舟 Coding Plan とは何ですか？

Volcano Engine のサブスクリプションサービスです。固定の月額で、トークンごとの従量課金ではなく大容量の利用枠が得られます。Doubao Seed、DeepSeek、GLM、Kimi など複数の主要モデルを Anthropic 互換エンドポイント経由で利用できるため、Claude Code を改造なしで接続できます。

### Q: なぜ `apikey` ではなく `codingapikey` なのですか？

火山方舟には独立した 2 種類の認証情報があります。

- `apikey`：従量課金エンドポイント用の通常の API キー
- `codingapikey`：専用エンドポイント `https://ark.cn-beijing.volces.com/api/coding` を使う Coding Plan のサブスクリプションキー。消費はプランの枠から差し引かれる

`x claude doubao` が読み取るのは `codingapikey` です。通常のキーでは認証に失敗します。

### Q: `x claude doubao` は裏側で何を設定していますか？

次の値をその起動に限って注入します。グローバル設定は変更しません。

| 設定項目 | 値 |
|--------|-----------|
| API エンドポイント | `https://ark.cn-beijing.volces.com/api/coding` |
| メインモデル | `doubao-seed-evolving`（`x doubao --cfg model=` で上書き可能） |
| サブエージェントモデル | メインモデルと同じ |
| 推論強度 | `auto`（Auto ルーティングが自動決定） |

### Q: 中国国内のネットワークからそのまま使えますか？

はい。エンドポイントは Volcano Engine の北京リージョン（`ark.cn-beijing.volces.com`）で稼働しており、プロキシなしで直接接続でき、レイテンシも安定しています。

### Q: 利用状況の確認や認証エラーの調査はどうすればいいですか？

まずキーが正しく保存されているか確認します。

```bash
x doubao --cur codingapikey model
```

キーが未設定と表示されたら、`x doubao --cfg codingapikey=<key>` を再実行してください。それでも認証に失敗する場合は、そのキーのアカウントで Coding Plan が有効になっているか（従量課金の残高だけではないか）を確認してください。
