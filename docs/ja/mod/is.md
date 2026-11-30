---
url: /ja/mod/is.md
---
# x is

値が期待条件を満たしているかを確認する判定ツールです。

複数値の一括判定に対応し、すべて通った場合のみ成功を返します。


::: tip ベストプラクティス：
1. 値を一括チェックする: 'x is int 1 2 3 4 5'
2. 未設定の変数をチェックする: 'x is unset VAR1 VAR2'
3. どのファイルが最新かチェックする: 'x is newest target src/* lib/*'
:::


## 使用例

整数のチェック: 複数の値が整数かを一括検証

```sh
x is int 42 100 -5 0
```

浮動小数点のチェック: 複数の値が浮動小数点数かを一括検証

```sh
x is float 3.14 -2.5 .5
```

正の数のチェック: 複数の値が0以上かを一括検証

```sh
x is positive 1 10 100
```

負の数のチェック: 複数の値が0未満かを一括検証

```sh
x is negative -1 -10 -100
```

範囲チェック: 値が[1,100]の範囲内かを検証

```sh
x is minmax 1 100 50 75
```

等価チェック: すべての値が等しいかを確認する

```sh
x is eq "a" "a" "a"
```

メンバーシップ: 値が候補リストにあるかを確認する

```sh
x is within "ok" pending success failed
```

区切りリスト: コンマ区切りリストに値が含まれるかを確認する

```sh
x is in "b" "a,b,c,d"
```

IPチェック: 値がIPv4アドレスかを検証

```sh
x is ip 192.168.1.1 10.0.0.1
```

ファイルの経過時間: ファイルがワイルドカードで一致したファイルより新しいかを確認する

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

ファイルの経過時間: ファイルがワイルドカードで一致したファイルより古いかを確認する

```sh
x is oldest cache.txt /tmp/*.tmp
```

変数のチェック: 変数が未設定かを検証

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

対話モード: 対話セッションで実行中かを確認する

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: Windows Subsystem for Linux で実行中かを確認する

```sh
x is wsl && echo "In WSL"
```

Termux: Android の Termux ターミナルで実行中かを確認する

```sh
x is termux && echo "In Termux"
```

適合性: 環境が advise 機能をサポートしているかを確認する

```sh
x is suitable_advise_env && x advise enable
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x is int](/ja/mod/is/int.md) | 値が整数かを確認する。複数値の一括判定に対応し、すべて通る必要がある |
| [x is float](/ja/mod/is/float.md) | 値が浮動小数点数かを確認する（小数点が必要）。一括判定に対応 |
| [x is positive](/ja/mod/is/positive.md) | 値が非負整数かを確認する（≥0）。一括判定に対応 |
| [x is negative](/ja/mod/is/negative.md) | 値が負の整数かを確認する（&lt;0）。一括判定に対応 |
| [x is minmax](/ja/mod/is/minmax.md) | 値が[min,max]の範囲内かを確認する。形式: x is minmax MIN MAX VALUE... |
| [x is eq](/ja/mod/is/eq.md) | 複数の値が等しいかを確認する。引数がない場合はstdinから読み取る |
| [x is within](/ja/mod/is/within.md) | 最初の値が以下の候補リストにあるかを確認する |
| [x is in](/ja/mod/is/in.md) | 区切り文字付きリストに値が含まれるかを確認する。デフォルトはコンマ。区切り文字はサフィックスで指定: in-、in_、in:、in/、in&#124; で - _ : / &#124; を使用。例: x is in a a,b,c |
| [x is ip](/ja/mod/is/ip.md) | 値がIPv4アドレスかを確認する。一括判定に対応 |
| [x is newest](/ja/mod/is/newest.md) | 最初のファイルが他より新しいかを確認する。ワイルドカードに対応 |
| [x is oldest](/ja/mod/is/oldest.md) | 最初のファイルが他より古いかを確認する。ワイルドカードに対応 |
| [x is unset](/ja/mod/is/unset.md) | 変数が未設定かを確認する。複数変数の一括判定に対応 |
| [x is interactive](/ja/mod/is/interactive.md) | 現在のセッションが対話型かを確認する（PS1または$-に i が含まれるかを検査） |
| [x is interactive_tty](/ja/mod/is/interactive_tty.md) | stdin が対話型TTYかを確認する（[ -t 0 ]） |
| [x is interactiveshell](/ja/mod/is/interactiveshell.md) | 現在のシェルが対話型かを確認する（$-に i が含まれるかを検査） |
| [x is repl](/ja/mod/is/repl.md) | 現在REPLモードかどうかを確認する（$___X_CMD_REPLを検査） |
| [x is stdout2tty](/ja/mod/is/stdout2tty.md) | stdout がTTYに接続されているかを確認する（[ -t 1 ]） |
| [x is wsl](/ja/mod/is/wsl.md) | WSL で実行中かを確認する（uname -r と /proc/version を検査） |
| [x is cygwin](/ja/mod/is/cygwin.md) | Cygwin で実行中かを確認する（OSTYPE と uname -o を検査） |
| [x is msys](/ja/mod/is/msys.md) | MSYS/MinGW 環境で実行中かを確認する |
| [x is gitbash](/ja/mod/is/gitbash.md) | Git Bash で実行中かを確認する（MSYS + Git 固有の変数に基づく） |
| [x is termux](/ja/mod/is/termux.md) | Termux で実行中かを確認する（PREFIX と /data/data/com.termux を検査） |
| [x is ish](/ja/mod/is/ish.md) | iSH で実行中かを確認する（iOS 上の Alpine Linux） |
| [x is suitable_pkg](/ja/mod/is/suitable_pkg.md) | 環境がパッケージのインストールに適しているかを確認する |
| [x is suitable_advise_env](/ja/mod/is/suitable_advise_env.md) | 環境が advise をサポートしているかを確認する（interactive+TTY+TERM が必要） |
| [x is suitable_advise_repl](/ja/mod/is/suitable_advise_repl.md) | 環境が advise REPL 機能をサポートしているかを確認する |
