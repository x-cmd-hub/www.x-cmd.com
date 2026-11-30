---
url: /ja/mod/retry/cookbook-2.md
---

# x retry – 再試行の対象

バイナリの retry コマンドは外部コマンドしか再試行できず、現在の shell で定義した shell 関数を再試行できないため、`x retry` モジュールの設計意図は shell 関数をサポートすることでした。

ただ、実際に使い込んでみると、特殊な扱いが必要な場合もいくつか出てきます。ここではそれらを説明します。

## alias で定義したコマンドを再試行する

alias はマクロのように振る舞うため定義時に展開される必要があり、その実行は `eval` 関数に依存しています。

たとえば、次のように alias を定義するとします:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

`x retry watch-some-file` を直接使うと、`command not found` になります。

この場合は `x retry eval 'watch-some-file'` と書けます

一般に、**一部の POSIX shell では alias の挙動がやや複雑なため、可能であれば関数を使うことを推奨します**。

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## 環境変数を渡す方法

たとえば、実行するコマンドが環境変数を必要とする場合:

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**方法 1**: retry の前に環境変数を付ける

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**方法 2**: `eval` を使う

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

実は、方法 3 の実装も検討しています:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

現時点では方法 3 は実装していません。必要となる使用ケースが見つかっていないためです。方法 1 にも方法 2 にも当てはまらない状況に遭遇したら、[お知らせください](https://x-cmd.com/start/community)。

## 同じ shell 内で nushell (または fish、pwsh、elvish など) に定義した関数を再試行する

現在はサポートしていません。非 POSIX shell 環境では x-cmd は外部コマンドとして実行され、nushell で定義した関数を渡すことができないためです。

ただし `x cd` と同様に、将来この機能のために専用の実装を提供する予定です。
