---
url: /ja/mod/repo/loc.md
---
# x repo loc

ローカルクローンのコード行数を数える（tokei）


::: tip
`x repo card` との役割分担: card は API のみで動作しディスクには触れず、loc はクローンまたは更新して作業ツリーを読む唯一の経路です。言語統計の定義も異なり、card の `language:` は既定ブランチにおける GitHub linguist の**バイト数**、loc はローカルツリーの**物理行数**です。linguist は vendored/generated のパスをスキップしますが tokei は数えるため、両者が食い違うのは正常です。
:::

::: tip
`total.code` は tokei 自身の Total であり、各言語の行数の合計とは**一致しません**。別のファイルに埋め込まれたコード（Markdown のフェンスドブロックなど）は Total には算入されますが、ホストとなる言語には算入されません。Total は「このリポジトリはどれくらい行あるか」に対する誠実な答えなので、より整齐に見える合計に置き換えずそのまま出力します。
:::

::: tip
作業ツリーに変更が残っていると更新は失敗します（merge がブロックされます）。これは致命的ではなく、ディスク上のままの状態で数え、YAML に `stale: true` の行が加わり、表の見出しには `(not refreshed)` と注記されます。`<id>@<wtname>` の形式は更新を一切発生させず、その worktree を現状のまま数えます。
:::


## 使用例

基本: 既定の --auto は TTY で色付き表、パイプ/リダイレクトで YAML を表示します

```sh
x repo loc jqlang/jq
```

合計を取り出す: yq で code / comments / blanks / files を取得します

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

特定の worktree を数える: @&lt;wtname&gt; はそのツリーを直接指し、更新は行いません

```sh
x repo loc x-bash/repo@feat~auth
```

## 使用方法

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tty` | 色付きテーブルでの出力を強制する |
| `--yml` | 生の YAML での出力を強制する |
| `--auto` | 出力形式を自動選択（既定。TTY なら --tty、パイプ/リダイレクトなら --yml） |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | リポジトリ id。x repo の他のサブコマンドと同様に解決されます（owner/repo、gh/owner/repo、先頭 / のあいまいなクエリ、worktree を指す &lt;id&gt;@&lt;wtname&gt;） |


### x repo loc id

リポジトリ id。x repo の他のサブコマンドと同様に解決されます（owner/repo、gh/owner/repo、先頭 / のあいまいなクエリ、worktree を指す &lt;id&gt;@&lt;wtname&gt;）


- **使用方法**:

```sh
x repo loc id
```