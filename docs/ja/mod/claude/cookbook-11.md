---
url: /ja/mod/claude/cookbook-11.md
---

# Claude Code を Gemini 3.0 モデルに切り替える - x claude router 設定ガイド

::: warning 重要なお知らせ
**claude-code-router はすでに機能しません。** Claude Code は 2.x 版で内部の認証ロジックを変更しましたが、claude-code-router は対応していません。プロジェクトの最終コード更新は 2026-01-06 で、打ち切られたようです。

詳細は [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues) を見てください。
:::

**`x claude router`** は [claude-code-router](https://github.com/musistudio/claude-code-router) を組み込んでおり、Claude Code は Anthropic のモデルに縛られず Gemini 3.0 につなげられるようになります。

## ステップ 1: Gemini API Key を入手する

Gemini 3.0 を試すには、まず Key が必要です:

1.  [Google AI Studio プラットフォーム](https://aistudio.google.com/app/api-keys) にアクセスし、Google アカウントでログインします。
2.  **"Get API key"** をクリックして Key を作成します。
    *   *Google は Gemini シリーズに無料プランを用意しており、個人の開発者のほとんどのコーディング需要を満たすには十分です。*
    *   *現在 Gemini API には gemini-3-pro-preview の無料プランがありません。Gemini 3.0 を引き続き試すには、Google アカウントを有料のプランへアップグレードする必要があります。*

## ステップ 2: ルーティング戦略を設定する

API Key を取得したら、次の手順で設定を完了します。

```bash
# 1. Gemini API key を設定
x gemini init
# Gemini の API Key は x-cmd 経由でも設定できます -> x gemini --cfg apikey="<your_api>"

# 2. claude code が Gemini 3.0 モデルを使うように設定
x claude router setup --gemini gemini-3-pro-preview
```

## ステップ 3: Claude Code を起動！

準備はすべて整いました。いまは「世界最強」の実力を確かめるときです。

```bash
# 起動！ Gemini 3.0 に正式に Claude Code を引き継いでもらう
x claude router code
```
