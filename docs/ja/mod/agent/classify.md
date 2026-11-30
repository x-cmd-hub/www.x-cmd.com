---
url: /ja/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

LLM を使ってコンテンツを事前定義されたカテゴリに分類する（--category で候補を定義、位置引数の `-` は stdin を読む）


::: info classify は LLM を使ってコンテンツを事前定義されたカテゴリに自動分類します。
--category &lt;name&gt; &lt;description&gt; で候補カテゴリを定義します（複数回指定可能）。

分類対象のコンテンツは引数として渡します。先頭の `-`（または `--pipe`、コンテンツ引数より前に配置）は stdin/パイプから読み取り、

引数も同時に指定された場合、stdin は &lt;STDIN&gt; ブロックとして後ろに追加されます。

コンテンツも `-` もない場合はエラーで終了します。

出力は 2 つの部分で構成されます。1 行目がカテゴリ名、その後の空行の後に複数行の markdown の理由が続きます。

該当するカテゴリがない場合、カテゴリは UNKNOWN となり、理由には候補を可能性の順に列挙します。
:::


## 使用例

例: ユーザーフィードバックを分類する

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

例: `-` を使ってパイプのコンテンツを分類する

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## 使用方法

```sh
x agent classify [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-`, `--pipe` | stdin/パイプから内容を読み取り、引数の内容の後ろに &lt;STDIN&gt; ブロックとして追加する（コンテンツ引数より前に置く必要がある） |
| `--category` | 候補カテゴリを定義する: --category &lt;name&gt; &lt;description&gt;（複数回使用可能） |
