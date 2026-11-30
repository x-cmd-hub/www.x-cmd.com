---
url: /ja/mod/fsiter.md
---
# x fsiter

柔軟なフィルタオプションでファイルやディレクトリを反復・検索します。

深さ優先の探索、ファイル/フォルダのフィルタリング、隠しファイルの処理に対応しています。

対話的な一覧表示と、スクリプト向けのクエリ機能の両方を

提供します。



デフォルトの動作（サブコマンドなし）は、現在のディレクトリの非隠し項目を一覧表示します。


::: tip これらのオプションは組み合わせ可能です: --file --hidden は隠しファイルを含むすべてのファイルを表示します。
--ls のフィルターオプション:

--file: ファイルのみ表示

--folder: ディレクトリのみ表示

--hidden: 隠しファイルを含める（. で始まるもの）

--hidden-only: 隠しファイルのみ表示






スクリプトでは --file_、--dir1_ などの内部関数を利用できます
:::


## 使用例

例: 現在のディレクトリの非隠蔽項目をすべて一覧表示する

```sh
x fsiter
```

例: /tmp ディレクトリの内容の一覧を表示する

```sh
x fsiter /tmp
```

例: ディレクトリの内容を明示的に一覧表示する

```sh
x fsiter --ls /home
```

例: ファイルのみを一覧表示する（ディレクトリを除く）

```sh
x fsiter --ls --file
```

例: ディレクトリのみを一覧表示する

```sh
x fsiter --ls --folder
```

例: 隠しファイルを含むすべての項目を一覧表示する

```sh
x fsiter --ls --hidden
```

例: 隠しファイルとディレクトリのみを一覧表示する

```sh
x fsiter --ls --hidden-only
```

例: 隠しファイルを含むすべてのファイルを一覧表示する

```sh
x fsiter --ls --file --hidden
```

例: /var 内の隠しディレクトリを含むすべてのディレクトリを一覧表示する

```sh
x fsiter --ls --folder --hidden /var
```

例: /home/user を深さ優先で走査し、各項目を出力する（直接の子のみ）

```sh
x fsiter --dfs /home/user 0 0 echo
```

例: 深さ制限付き DFS（maxdepth=2、現在 + 2 階層）

```sh
x fsiter --dfs /home/user 0 2 echo
```

例: /var/log 内の項目数を数える

```sh
x fsiter --filecount /var/log
```

例: ディレクトリが空かどうかを確認する

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

例: 現在ディレクトリにパターンに一致するファイルが存在するか確認する

```sh
x fsiter --exist .bashrc && echo "Found"
```

例: /etc 内のすべてのファイル（隠しファイル含む）数を数える

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

例: 深さ制限 1 の DFS でファイル内容を表示（現在のディレクトリ+サブディレクトリ）

```sh
x fsiter --dfs . 0 1 cat
```

例: 隠し設定ファイルを件数制限付きで一覧表示する

```sh
x fsiter --ls --hidden ~/.config | head -20
```

例: /usr/bin 内の実行可能ファイル数を数える

```sh
x fsiter --filecount /usr/bin
```

例: パターンに一致するファイルを確認して処理する

```sh
x fsiter --exist config && cat config*
```

例: 詳細付きでログファイルの一覧を表示する

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

例: すべてのソースファイルの MD5 を計算する

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

例: 深さ制限（maxdepth=2）付きでファイル情報を取得する

```sh
x fsiter --dfs /home 0 2 stat
```

例: ディレクトリが空の場合のみ削除する

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

例: 隠しディレクトリの数を数える

```sh
x fsiter --ls --folder --hidden | wc -l
```

例: ファイル数をファイルに保存する

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

例: 現在のディレクトリのすべての .sh ファイルを一覧表示する

```sh
x fsiter --glob . "*.sh"
```

例: /etc 内のすべての .conf ファイルを一覧表示する

```sh
x fsiter --glob /etc "*.conf"
```

例: すべての .c と .h ファイルを一覧表示する

```sh
x fsiter --glob . "*.[ch]"
```

例: src ディレクトリ内で test_ で始まる項目を一覧表示する

```sh
x fsiter --glob src "test_*"
```

例: glob マッチで .log ファイルをすべて削除する

```sh
x fsiter --glob . "*.log" | xargs rm
```

例: cron/default/ ディレクトリの内容を表示（末尾の / はディレクトリのみに一致）

```sh
x fsiter --glob . "cron/default/"
```

例: 複数階層の glob - job の任意のサブディレクトリ内で crontab.tsv を探す

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

例: 複数階層の glob - 任意のパスの 2 階層下で crontab.tsv を探す

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fsiter --ls](/ja/mod/fsiter/--ls.md) | ディレクトリの内容をフィルタオプション付きで一覧表示する（サブコマンドがない場合のデフォルト） |
| [x fsiter --dfs](/ja/mod/fsiter/--dfs.md) | ディレクトリツリーを深さ優先で探索する |
| [x fsiter --filecount](/ja/mod/fsiter/--filecount.md) | ディレクトリ内の項目数を数える |
| [x fsiter --dirempty](/ja/mod/fsiter/--dirempty.md) | ディレクトリが空かどうかを確認する（空なら 0、そうでなければ 1 を返す） |
| [x fsiter --exist](/ja/mod/fsiter/--exist.md) | 現在ディレクトリにパターンに一致するファイル/ディレクトリが存在するか確認する |
| [x fsiter --count_](/ja/mod/fsiter/--count_.md) | x_ 変数で一致したファイル数を返す（現在ディレクトリ内で *pattern* を検索） |
| [x fsiter --glob](/ja/mod/fsiter/--glob.md) | 指定したディレクトリ内で glob パターンに一致する項目を一覧表示する |
| [x fsiter --file_](/ja/mod/fsiter/--file_.md) | [スクリプト] すべてのファイルを取得（改行区切り、x_ で返す） |
| [x fsiter --file1_](/ja/mod/fsiter/--file1_.md) | [スクリプト] 最初のファイルのみ取得（x_ で返す） |
| [x fsiter --file01_](/ja/mod/fsiter/--file01_.md) | [スクリプト] ファイルがちょうど 1 個ある場合のみ取得（x_ で返す） |
| [x fsiter --dir_](/ja/mod/fsiter/--dir_.md) | [スクリプト] すべてのディレクトリを取得（改行区切り、x_ で返す） |
| [x fsiter --dir1_](/ja/mod/fsiter/--dir1_.md) | [スクリプト] 最初のディレクトリのみ取得（x_ で返す） |
| [x fsiter --dir01_](/ja/mod/fsiter/--dir01_.md) | [スクリプト] ディレクトリがちょうど 1 個ある場合のみ取得（x_ で返す） |
