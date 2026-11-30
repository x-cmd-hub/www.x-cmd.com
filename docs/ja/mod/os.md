---
url: /ja/mod/os.md
---
# x os

名前、アーキテクチャ、リリース、稼働時間、ロード平均などのオペレーティングシステムの

情報を表示します。hostname、CPU エンディアン、path などの関連モジュールへの

ショートカットも提供します。


::: tip name_、arch_、uname_、uptime_ の各バリアントは x_ 変数で値を返すため、
効率的なスクリプト処理ができます。getname_、getarch_ の各バリアントは

キャッシュを迂回します。
:::

::: tip 'x os is' でサポートされるパラメータ: linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix。そのうち wsl は WSL 環境（WSL_INTEROP 検出）、

termux は Termux Android ターミナル、gitbash は Git Bash 環境（MSYSTEM 検出）を判定し、

その他は OS 名と照合する（win は CYGWIN/MSYS/MINGW/Windows を含む）。
:::


## 使用例

例: 現在のオペレーティングシステム名を表示する

```sh
x os name
```

例: 現在のアーキテクチャを表示する

```sh
x os arch
```

テスト: システムが Linux かどうかを確認する（0/1 を返す）

```sh
x os is linux
```

テスト: WSL 環境で実行されているかを確認する

```sh
x os is wsl
```

例: システムの稼働時間を表示する

```sh
x os uptime
```

例: システムのロード平均を表示する

```sh
x os loadavg
```

例: オペレーティングシステムのリリース情報を表示する

```sh
x os release
```

例: 短いホスト名を表示する（hostname モジュール経由）

```sh
x os hostname --short
```

例: システムのエンディアンを表示する（cpu モジュール経由）

```sh
x os endianness
```

例: PATH 変数を一覧表示する（path モジュール経由）

```sh
x os path
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x os name](/ja/mod/os/name.md) | 現在のオペレーティングシステム名を表示する |
| [x os name_](/ja/mod/os/name_.md) | x_ 変数でオペレーティングシステム名を返す（キャッシュ付き、スクリプト用） |
| [x os getname_](/ja/mod/os/getname_.md) | x_ 変数でオペレーティングシステム名を返す（キャッシュなし、直接検出） |
| [x os arch](/ja/mod/os/arch.md) | 現在のアーキテクチャを表示する |
| [x os arch_](/ja/mod/os/arch_.md) | x_ 変数でアーキテクチャを返す（キャッシュ付き、スクリプト用） |
| [x os getarch_](/ja/mod/os/getarch_.md) | x_ 変数でアーキテクチャを返す（キャッシュなし、直接検出） |
| [x os uname](/ja/mod/os/uname.md) | 現在の uname 値を表示する |
| [x os uname_](/ja/mod/os/uname_.md) | x_ 変数で uname を返す（キャッシュ付き、スクリプト用） |
| [x os is](/ja/mod/os/is.md) | システムが指定されたタイプに一致するかを確認する。0 または 1 を返す |
| [x os lsname](/ja/mod/os/lsname.md) | サポートされているすべてのオペレーティングシステム名を一覧表示する |
| [x os lsarch](/ja/mod/os/lsarch.md) | サポートされているすべてのアーキテクチャ名を一覧表示する |
| [x os lsuname](/ja/mod/os/lsuname.md) | サポートされているすべての uname 値を一覧表示する |
| [x os release](/ja/mod/os/release.md) | システムのリリース詳細情報を表示する |
| [x os rname](/ja/mod/os/rname.md) | システムのリリース名を表示する |
| [x os uptime](/ja/mod/os/uptime.md) | システムの稼働時間を秒単位で表示する |
| [x os uptime_](/ja/mod/os/uptime_.md) | x_ 変数で稼働秒数を返す（キャッシュ付き、スクリプト用） |
| [x os loadavg](/ja/mod/os/loadavg.md) | システムのロード平均を表示する（1分、5分、15分） |
| [x os hostname](/ja/mod/os/hostname.md) | システムのホスト名を表示する（hostname モジュールへのショートカット） |
| [x os path](/ja/mod/os/path.md) | PATH 環境変数を一覧表示する（path モジュールへのショートカット） |
| [x os cpu](/ja/mod/os/cpu.md) | CPU 情報を表示する（cpu モジュールへのショートカット） |
