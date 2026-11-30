---
url: /ja/mod/codex/cookbook-3.md
---

# `x codex` によるサードパーティモデルの統合方法

Codex は既定で OpenAI の ChatGPT 系のモデルを使います。中国本土のユーザーにとっては、ChatGPT へのアクセスがネットワークやアカウントの制限に阻まれることがあります。`x codex` モジュールは `zhipu` や `minimax` などのサブコマンドを用意しており、Codex を Zhipu AI や MiniMax といった中国のサードパーティモデルに切り替えられます。VPN も海外アカウントも不要で、応答も速く、アクセスも安定します。

各プロバイダの統合手順を以下に示します。

## Zhipu AI の統合

Zhipu AI は中国有数の大手言語モデルプロバイダです。GLM 系のモデル（GLM-5.3 など）は、コード生成や知識Q&A といった場面で安定した性能を出します。

### Zhipu API Key の取得

::::ol
:::li Zhipu AI オープンプラットフォームに登録してログインする
[Zhipu AI オープンプラットフォーム](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) にアクセスしてアカウントを作成します。
:::

:::li API Key を作成する
「API Keys」ページで新しいキーを生成します。プロジェクトごとに別のキーを用意しておくと、管理や使用状況の把握が楽になるためおすすめします。
:::
::::

### Codex を起動して Zhipu と連携する

Key を設定したら、x-cmd が用意しているショートカットコマンドで起動します。

::::ol
:::li x-cmd で Zhipu を設定する
```bash
x zhipu init
# または手動で設定: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Codex を起動する
```bash
x codex zhipu
```
:::
::::

環境変数で直接起動することもできます:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## MiniMax の統合

### MiniMax API Key の取得

::::ol
:::li MiniMax Console にアクセスする
[MiniMax Console](https://platform.minimaxi.com/user-center/basic-information/interface-key) にアクセスしてアカウントを作成します。
:::

:::li API Key を作成する
アカウントの設定で新しいキーを生成します。
:::
::::

### Codex を起動して MiniMax-M3 と連携する

Key を設定したら、x-cmd が用意しているショートカットコマンドで起動します。

::::ol
:::li x-cmd で MiniMax を設定する
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Codex を起動する
```bash
x codex minimax
```
:::
::::

環境変数で直接起動することもできます:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

設定ができれば、Codex は対応するプロバイダのモデルでプログラミングの依頼を処理します。操作はネイティブの ChatGPT モデルとほぼ同じで、新しいコマンドライン操作を覚える必要はありません。
