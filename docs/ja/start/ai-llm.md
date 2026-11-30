---
url: /ja/start/ai-llm.md
---

# AI/LLM に関する取り組み

x-cmd は、AI/LLM の機能をできるだけシンプルな方法で導入し、ユーザーの作業効率を高めることに取り組んでいます。


## ローカルモデルとクラウドモデルは互いに補完し、それぞれの強みを発揮する

1. 各種 LLM サービスの CLI を統一した形でラッパーとして提供しました。ユーザーは `@gpt`、`@gpt4`、`@gpt`、`@gemini`、`@o` (ollama) を、現在のシェル環境（変数、ファイル）と シームレスに組み合わせて LLM と対話できます。
2. ローカルの LLM はプライバシーを守るとともにクラウドの LLM を補完しうるものだと考えています。私たちのソリューションは、ローカル LLM とクラウド LLM のシームレスな相互作用の上に構築されており、それぞれが強みを発揮します。
3. ローカルモデルサービスにおいては [ollama](https://ollama.ai) のサポートに注力しています。実際の利用体験に基づいて `ls`（ローカルにダウンロードしたモデルの確認）、`la`（利用可能なモデル一覧の確認）、`run`、`pull` を強化しました。さらに ollama api をベースに、openai、gemini、mistral、moonshot の各モジュールと一貫したインターフェースも実装しています。


ここでは、gemini、ollama、gpt-4o と対話してタスクを完了させる例を示します。

## AI アプリケーションのモジュール

コマンドラインでの LLM 利用体験を改善し、LLM の支えによってユーザーがより効率よくタスクを完了できるようにすることに注力しています。

1. [co モジュール -- copilot](https://x-cmd.com/mod/co): x-cmd は LLM で強化できるすべての従来のコマンドを強化していきます。LLM のハルシネーションを減らすためにプロンプトを追加し、最終的には llama 3 8B のようなモデルが、多くのシーンでユーザーの自然な言語から正しいコマンドを生成できるようにすることを目標としています。
2. コマンドラインの結果はすべて、チャットインターフェイスを実装した LLM CLI にパイプできます -- @o ([ollama](/ja/mod/ollama.md))、@gpt ([openai](/ja/mod/openai.md), gpt3.5)、@gpt4 ([openai](/ja/mod/openai.md) gpt4)、@gemini ([gemini](/ja/mod/gemini.md)) -- ユーザーのプロンプトからテキストを生成することも、チャットを開始して結果について話し合います。
3. x-cmd は LLM の能力をフル活用し、翻訳 (tran)、執筆 ([writer](/ja/mod/writer.md))、ローカル画像からテキストへの変換 (llava)、ローカル音声からテキストへの変換 ([whisper](/ja/mod/whisper.md)) などの LLM アプリケーションモジュールを提供します。

開発中ですご期待ください:

1. 領域ごとにカスタマイズできます。x-cmd のシェルは組み合わせやすく拡張も容易なので、x-cmd のモジュール機構と LLM Agent 技術を使って、従来のコマンドの機能を拡張していきます。
2. x-cmd は 500 以上のオープンソース pkg を活用して、LLM にさらに多くの推進力を注入します。


ここでは co と tran を試した例を示します。


## 関連する [AI/LLM モジュール](/ja/mod/llmf.md)

- API クライアント:
  - [openai](/ja/mod/openai.md): OpenAI の Webservice クライアント
  - [gemini](/ja/mod/gemini.md): Gemini の Webservice クライアント
  - [mistral](/ja/mod/mistral.md): Mistral の Webservice クライアント
  - [moonshot](/ja/mod/moonshot.md): Moonshot の Webservice クライアント
  - [jina](/ja/mod/jina.md): Jina の Webservice クライアント

- ローカルモデルとアプリケーションモジュール:
  - [ollama](/ja/mod/ollama.md): Ollama CLI の強化 (ls、la、run、pull の対話的な強化) と Webservice クライアント
  - [llmf](/ja/mod/llmf.md): このモジュールはローカルモデルの管理と、llamacpp ベースの api webservice クライアントを提供します
  - llava
  - [whisper](/ja/mod/whisper.md): ローカル AI 音声認識

- アプリケーション:
  - tran: 多様な形式とバッチ処理環境に対応した翻訳モジュール (TODO)
  - txt: コマンドラインからテキスト内容を管理します
  - md: シンタックスハイライトにより Markdown 文書をより優雅にプレビューします。 (TODO)
  - chat: Chatgpt のコマンドラインツール
  - coco: coco はコード関連の操作を提供します。私たちの言語モジュールは `,` と `,,` をサポートしています
  - co: copilot の略で、ローカルで実行できるシェルコマンドを生成します。可能であれば 1 行で完結する形を好みます

## 関連する [AI/LLM パッケージ](/ja/pkg/whispercpp.md)

- [how2](/ja/pkg/how2.md): how2 は、Unix シェルであるタスクを達成する最も簡単な方法を見つけるためのツールです。
- [catai](/ja/pkg/catai.md): CatAI は TypeScript で書かれたコマンドラインソフトウェアで、ユーザーがチャットインターフェイスを通じて自分のマシン上で GGUF (Generalized Galerkin Unstructured Finite element) モデルを実行できるようにします。
- [whispercpp](/ja/pkg/whispercpp.md): whisper.cpp は C/C++ で書かれた軽量な音声認識ライブラリで、OpenAI の Whisper モデルに基づく移植版です。ディープラーニングモデルによって音声からテキストへの変換を実現することを目的としています。
- llamafile:

## TODO

現在、登場してきている AI ソフトウェアがとても多く、すべてを pkg に統合することはできません。ここにはまだ統合していない AI ツールを先に挙げており、ユーザーが参照することもできます:

- [LocalAI](https://localai.io/basics/getting_started/)
