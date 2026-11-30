---
url: /ja/mod/eget/snap.md
---
# x eget snap

PATH にインストールせずに即座にダウンロードして実行する; npx のように


::: tip
初回の実行ではダウンロードしてローカルにキャッシュされ、以降の実行ではネットワークのオーバーヘッドがゼロになります。
:::

::: tip
--auto-check-update 1d: 1日後に GitHub Release を自動的にチェックして新バージョンを確認する。最小間隔は 5m。失敗した場合も再試行まで同じ 5m のクールダウン。
:::


## 使用例

ripgrep を直接実行する

```sh
x eget snap BurntSushi/ripgrep --version
```

拡張子でファイルを検索する

```sh
x eget snap sharkdp/fd -e py -e js .
```

tmux の中で fzf を実行する

```sh
x eget snap junegunn/fzf --tmux
```

毎日自動的に更新を確認する

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

特定のバージョンを実行する

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

更新のチェックを強制する

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## 使用方法

```sh
x eget snap [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--auto-check-update` |  | 定期的に GitHub Release をチェックして新バージョンを確認する (例: 1d、1h、5m、最小 5m) |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--update` | キャッシュを無視して更新のチェックを強制する |
| `-t`, `--tag` | バージョンタグを指定する |
| `-s`, `--system` | 対象プラットフォームを指定する (例: linux/amd64) |
| `-q`, `--quiet` | 静音モード |
