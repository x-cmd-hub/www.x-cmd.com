---
url: /ja/mod/assert.md
---
# x assert

テスト結果を検証するためのアサーションツール。



失敗した場合は 0 以外の終了コードを返します。

プロジェクト: https://github.com/x-bash/assert


::: tip テストのベストプラクティス:
1. コマンド成功には 'x assert -- [ test ]' を使用
2. 予期失敗には 'x assert ! cmd' を使用
3. 変数は引用符で囲む: 'x assert === "$a" "$b"'
4. ^ で否定: 'x assert is-file ^nonexist'
5. 変数リーク検出: 'x assert var save' → 関数呼び出し → 'x assert var cmp'
:::


## 使用例

テスト: コマンドが 0 を返して成功することを確認

```sh
x assert true [ 1 -eq 1 ]
```

テスト: コマンドが 0 以外で失敗することを確認

```sh
x assert ! false
```

テスト: stderr を無視して、コマンドが成功することを確認

```sh
x assert exit-0 noisy_cmd
```

テスト: 複数の値がすべて整数であることを一括検証

```sh
x assert is-int 1 2 3 4 5
```

テスト: 複数の浮動小数点数を一括検証

```sh
x assert is-float 3.14 2.718 0.5
```

テスト: 複数の正の整数 (&gt;0) を一括検証

```sh
x assert is-positive 42 100 999
```

テスト: 複数の変数が設定されていることを一括検証

```sh
x assert is-set HOME PATH USER
```

テスト: 複数の変数が設定されていないことを一括検証（^否定）

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

テスト: 複数の値がすべて等しいことを確認 (3つ以上)

```sh
x assert === "$a" "$b" "$c" "$d"
```

テスト: 値が複数の候補のいずれかに含まれることを確認

```sh
x assert == "$status" pending running completed failed
```

テスト: 複雑な正規表現によるマッチ

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

テスト: glob が複数のパターン (4つ以上) のいずれかに一致

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

テスト: 複数のファイルが存在することを一括検証

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

テスト: 複数のディレクトリが存在することを一括検証

```sh
x assert is-folder /tmp /var /home
```

テスト: 複数のファイルが存在しないことを一括検証（^否定）

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

テスト: stdout 出力を確認 (heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

テスト: stdout 出力を確認 (パイプ)

```sh
echo expected | x assert stdout cat
```

テスト: stderr 出力を確認

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

テスト: カスタム終了コードを確認

```sh
x assert return-42 mycmd
```

テスト: 変数のスナップショットを保存

```sh
x assert var save
```

テスト: スナップショットを比較（変数リーク検出）

```sh
x assert var cmp
```

テスト: 関数が意図せずグローバル変数を変更していないか検出

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

テスト: 新しい変数 my_func_result を許可（+宣言）

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

テスト: count と status の変更を許可（:宣言）

```sh
x assert var save
process_data
x assert var cmp :count :status

```

テスト: コマンドが特定の終了コードで失敗することを確認

```sh
x assert exit-42 false
```

テスト: 複数のアサーションを組み合わせて複雑な検証を行う

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## 使用方法

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--`, `true` | コマンドが成功することを期待します (0 を返す)。例: x assert -- [ -f file ] |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x assert set-errexit](/ja/mod/assert/set-errexit.md) | errexit モードを有効化: アサーション失敗時に直ちにスクリプトを終了 |
| [x assert unset-errexit](/ja/mod/assert/unset-errexit.md) | errexit モードを無効化 |
| [x assert var](/ja/mod/assert/var.md) | 変数のスナップショット: save は保存、cmp は変更を比較 (+新規/-削除/:変更)、print は表示 |
| [x assert is-nonempty](/ja/mod/assert/is-nonempty.md) | ファイルが空でないことを期待します (サイズ &gt; 0) |
| [x assert is-int](/ja/mod/assert/is-int.md) | 整数を期待します。複数値に対応 |
| [x assert is-float](/ja/mod/assert/is-float.md) | 浮動小数点数を期待します |
| [x assert is-positive](/ja/mod/assert/is-positive.md) | 正の整数 (&gt;0) を期待します。注意: 0 は正の数ではありません |
| [x assert is-eq](/ja/mod/assert/is-eq.md) | 2つの値が等しいことを期待します |
| [x assert is-set](/ja/mod/assert/is-set.md) | 変数が設定されていることを期待します。^var で未設定を確認 |
| [x assert is-exsited](/ja/mod/assert/is-exsited.md) | ファイル/ディレクトリの存在を期待します |
| [x assert is-file](/ja/mod/assert/is-file.md) | 通常ファイルを期待します |
| [x assert is-folder](/ja/mod/assert/is-folder.md) | ディレクトリを期待します |
| [x assert is-pipe](/ja/mod/assert/is-pipe.md) | 名前付きパイプ (FIFO) を期待します |
| [x assert is-socket](/ja/mod/assert/is-socket.md) | ソケットファイルを期待します |
| [x assert is-link](/ja/mod/assert/is-link.md) | シンボリックリンクを期待します |
| [x assert is-readable](/ja/mod/assert/is-readable.md) | ファイルが読み取り可能であることを期待します |
| [x assert is-writable](/ja/mod/assert/is-writable.md) | ファイルが書き込み可能であることを期待します |
| [x assert is-executable](/ja/mod/assert/is-executable.md) | ファイルが実行可能であることを期待します |
| [x assert ===](/ja/mod/assert/===.md) | すべての値が等しいことを期待します |
| [x assert ==](/ja/mod/assert/==.md) | 最初の値がリスト内のいずれかと一致することを期待します |
| [x assert =-](/ja/mod/assert/=-.md) | 値がケースパターン (glob) に一致することを期待します |
| [x assert ==-](/ja/mod/assert/==-.md) | 値が指定された値に含まれることを期待します（大文字小文字を区別しない） |
| [x assert stdout](/ja/mod/assert/stdout.md) | stdout が stdin の内容と等しいことを期待します (heredoc 形式) |
| [x assert stderr](/ja/mod/assert/stderr.md) | stderr が stdin の内容と等しいことを期待します |
| [x assert ypart](/ja/mod/assert/ypart.md) | yml の内容が期待した内容を含む、または等しいことを期待します |
