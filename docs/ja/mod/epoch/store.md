---
url: /ja/mod/epoch/store.md
---
# x epoch store

ストアを基盤とする epoch ファイル操作（write / read / is / rm）。--store/--fp でパスを上書きできます


::: info
パス解決: --fp &lt;path&gt; はすべてを上書きします。そうでなければ &lt;--store&gt;/&lt;key&gt;、デフォルトは --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
ストアファイルの鮮度を素早く確認するには？ `x epoch store --le 5m <key>` だけで OK。サブコマンドを省略すると既定で is になります
:::

::: tip
メタデータ行（例: key=v version=2）を書き足しましたか？ `read` は 1 行目（epoch）のみを取り、残りは `cat` / `tail -n +2` / `awk` を使ってください
:::

::: tip
ミリ秒精度が必要なら？ write に --real を付けるとファイルは 1710000000.123 になり、is が小数点を見て自動的にミリ秒精度を使います
:::


## 使用例

例: ビルド成果物に現在の epoch を記録する

```sh
x epoch store write build-artifacts
```

例: 直近 1 時間以内に記録されたビルド成果物は新鮮とみなす

```sh
x epoch store is --le 1h build-artifacts
```

例: ビルドのタイムスタンプを読み取る（スクリプト内で比較可能）

```sh
x epoch store read build-artifacts
```

例: ビルドのスタンプを削除（無ければエラーなし）

```sh
x epoch store rm build-artifacts
```

シナリオ: パッケージメタデータに記録 + 7 日 TTL チェック（完全な流れ）

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

シナリオ: 書き込み後にファイル全体（メタデータ行を含む）を確認

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

シナリオ: ユーザーキャッシュディレクトリのタイムスタンプ + 1 日 TTL チェック

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | 現在の epoch を &lt;store&gt;/&lt;key&gt; に書き込む（1 行目 = epoch、以降の行 = メタデータ） |
| [x epoch store read](#x-epoch-store-read) | &lt;store&gt;/&lt;key&gt; を読み取って出力（1 行目 = epoch のみ） |
| [x epoch store is](#x-epoch-store-is) | &lt;store&gt;/&lt;key&gt; が現在から一定期間内か確認する（--le と/または --ge の指定が必須） |
| [x epoch store exist](#x-epoch-store-exist) | &lt;store&gt;/&lt;key&gt; が存在するかを調べる（ストアのパス解決経由。終了コード 0/1、出力なし） |
| [x epoch store rm](#x-epoch-store-rm) | &lt;store&gt;/&lt;key&gt; を削除する（ファイルが無くてもエラーにならない） |
| [x epoch store which](#x-epoch-store-which) | &lt;store&gt;/&lt;key&gt; の解決されたパスを出力（ファイル I/O はせず、パス解決のみ） |


### x epoch store write

現在の epoch を &lt;store&gt;/&lt;key&gt; に書き込む（1 行目 = epoch、以降の行 = メタデータ）


- **使用例**:

例: ビルド成果物に現在の epoch を記録する

```sh
x epoch store write build-artifacts
```

例: real 形式で書き込む（is がミリ秒精度を自動判別）

```sh
x epoch store write --real build-artifacts
```

例: epoch を書いてからメタデータ行を追加する。ユーザーキャッシュディレクトリには --fp を使う

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **使用方法**:

```sh
x epoch store write [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--real` | 小数点付き秒数（例: 1710000000.123）を書き込む。is は自動的にミリ秒精度を使う |
| `--store` &lt;dir&gt; | ストアディレクトリを上書きする（既定: $___X_CMD_ROOT_DATA/epoch/store） |
| `--fp` &lt;path&gt; | 明示的なフルファイルパスを使う（--store + &lt;key&gt; より優先） |


### x epoch store read

&lt;store&gt;/&lt;key&gt; を読み取って出力（1 行目 = epoch のみ）


- **使用例**:

例: ビルド成果物のタイムスタンプを読み取る

```sh
x epoch store read build-artifacts
```

例: ユーザーキャッシュディレクトリの明示的なパスには --fp を使う

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **使用方法**:

```sh
x epoch store read [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--store` &lt;dir&gt; | ストアディレクトリを上書きする |
| `--fp` &lt;path&gt; | 明示的なフルファイルパスを使う |


### x epoch store is

&lt;store&gt;/&lt;key&gt; が現在から一定期間内か確認する（--le と/または --ge の指定が必須）


- **使用例**:

例: 直近 1 時間以内に記録されたビルド成果物は新鮮とみなす

```sh
x epoch store is --le 1h build-artifacts
```

例: パッケージメタデータの経過時間が 1 分〜5 分

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

例: --fp を使ってユーザーキャッシュディレクトリの 1 日 TTL をチェック

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

例: キャッシュは存在するが 1 時間を超えている — 再生成が必要

```sh
x epoch store is --ge 1h build-artifacts
```

- **使用方法**:

```sh
x epoch store is [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | 上限: 現在からこの期間内である必要がある（--ge を指定しない限り必須）。--in は同義語 |
| `--ge` &lt;duration&gt; | 下限: 少なくともこの期間経過していること（例: 1h = 1 時間以上前） |
| `--store` &lt;dir&gt; | ストアディレクトリを上書きする |
| `--fp` &lt;path&gt; | 明示的なフルファイルパスを使う（--store + &lt;key&gt; より優先） |


### x epoch store exist

&lt;store&gt;/&lt;key&gt; が存在するかを調べる（ストアのパス解決経由。終了コード 0/1、出力なし）


- **使用例**:

例: キャッシュファイルが存在する場合のみ続行

```sh
x epoch store exist build-artifacts
```

例: キャッシュが 1 時間を超えている — 再生成が必要

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **使用方法**:

```sh
x epoch store exist [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--store` &lt;dir&gt; | ストアディレクトリを上書きする |
| `--fp` &lt;path&gt; | 明示的なフルファイルパスを使う |


### x epoch store rm

&lt;store&gt;/&lt;key&gt; を削除する（ファイルが無くてもエラーにならない）


- **使用例**:

例: ビルドのスタンプを削除（無ければエラーなし）

```sh
x epoch store rm build-artifacts
```

例: ユーザーキャッシュディレクトリの明示的なパスを削除するには --fp を使う

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **使用方法**:

```sh
x epoch store rm [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--store` &lt;dir&gt; | ストアディレクトリを上書きする |
| `--fp` &lt;path&gt; | 明示的なフルファイルパスを使う |


### x epoch store which

&lt;store&gt;/&lt;key&gt; の解決されたパスを出力（ファイル I/O はせず、パス解決のみ）


- **使用例**:

例: &lt;store&gt;/build-artifacts のフルパスを出力

```sh
x epoch store which build-artifacts
```

例: --store を使うと任意のディレクトリでの解決パスを確認できる

```sh
x epoch store which --store /tmp/alt build-artifacts
```

例: --fp はユーザーキャッシュディレクトリの明示的なパスをそのまま表示するだけ

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **使用方法**:

```sh
x epoch store which [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--store` &lt;dir&gt; | ストアディレクトリを上書きする |
| `--fp` &lt;path&gt; | 明示的なフルファイルパスを使う |
