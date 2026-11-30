---
url: /ja/mod/codex/cookbook-2.md
---

# `x codex ds` - ChatGPT アカウントは不要！ 低いハードルのまま Codex を DeepSeek AI モデルに接続する

DeepSeek V4 ファミリーは OpenAI Responses API に対応したので、Codex は DeepSeek をそのままバックエンドモデルとして使えます。OpenAI のモデルで接続の不具合やレイテンシ、コストの問題に遭遇しているなら、DeepSeek に切り替えたほうが安定し、コストも抑えられます。

## DeepSeek API Key の取得

::::ol
:::li DeepSeek プラットフォームに登録してログインする
[DeepSeek プラットフォーム](https://platform.deepseek.com/api_keys) にアクセスしてアカウントを作成します。
:::

:::li API Key を作成する
「API Keys」ページで新しいキーを生成します。プロジェクトごとに別のキーを用意しておくと、管理や使用状況の把握が楽になるためおすすめします。
:::
::::

## DeepSeek とともに Codex を起動する

Key を設定したら、x-cmd のショートカットで Codex を起動します。

::::ol
:::li x-cmd で DeepSeek を設定する
```bash
x deepseek init
# または手動で設定: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Codex を起動する
```bash
x codex ds
```
:::
::::

環境変数で直接起動することもできます:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` は既定で `deepseek-v4-flash` モデルを使い、`https://api.deepseek.com` の DeepSeek Responses API エンドポイントに接続します。エージェントのワークフローと CLI の操作は、ネイティブの ChatGPT モデルとほぼ同じです。

## 公式の DeepSeek セットアップスクリプトとはどう違うのか

公式の DeepSeek セットアップガイドは、通常 `~/.codex/config.toml` と `models.json` を直接編集し、DeepSeek のモデルとプロバイダのエントリをグローバル設定に書き込むよう指示します。これは動くものの、いくつかの欠点があります:

- **既存の設定を変更してしまう**: `~/.codex/config.toml` に独自の `model`、`provider`、承認ポリシー、MCP、hooks などがすでに入っている場合、直接編集するとそれらの設定を壊してしまう可能性があります。
- **モデルの切り替えが面倒**: OpenAI に戻すには、また設定を作り直す必要があります。

`x codex ds` は別のアプローチを取ります。Codex の `--config` 引数を使い、DeepSeek の設定を**今回の起動にだけ有効な上書き**として渡すのです:

- **グローバル設定は変更されない**: 影響するのはそのときの Codex プロセスだけ。元の `config.toml` と `models.json` はそのまま残ります。
- **OpenAI と DeepSeek は併用できる**: ふつうに `x codex` を実行すれば OpenAI の設定が使われ、`x codex ds` のときだけ一時的に DeepSeek に切り替わります。
