---
url: /ja/mod/ollama/cookbook-1.md
---

# x ollama - ローカル LLM ランタイムツール

ローカルで大規模言語モデルを実行したいですか？Ollama なら簡単にできます。`x ollama` は Ollama をラップしており、都合のよいローカル AI 体験を提供します。

## クイックスタート

```sh
x ollama                # 会話を開始
x ollama chat llama2   # llama2 と対話
```

## 主な機能

### モデルの管理

```sh
x ollama list           # ダウンロード済みモデルの一覧を表示
x ollama pull llama2   # モデルをダウンロード
x ollama rm llama2     # モデルを削除
```

### モデルの実行

```sh
x ollama run llama2    # モデルを実行
x ollama chat          # chat モード
x ollama generate      # generate モード
```

### クイック操作

```sh
x ollama <model> "question" # クイック質問
```

## 対応モデル

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
初回はモデルのダウンロードが必要なので少し時間がかかります。ダウンロードが終われば、以降の操作はすぐ済みます！
:::

## 活用シーン

*   ローカル AI 体験
*   プライバシーに敏感なシーン（データはローカルから外に出ません）
*   オフラインでの利用
*   開発とテスト
