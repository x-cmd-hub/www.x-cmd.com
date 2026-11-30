---
url: /ja/mod/eget/use.md
---
# x eget use

バイナリを ~/.local/bin にインストールする


::: tip
先に snap する必要はありません — 自動的にダウンロードしてインストールします。snap のキャッシュがあれば使用します。
:::


## 使用例

名前だけでインストールする (自動的に jqlang/jq に解決される)

```sh
x eget use jq
```

owner/repo でインストールする

```sh
x eget use BurntSushi/ripgrep
```

特定のバージョンをインストールする

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

任意のディレクトリにインストールする

```sh
x eget use --to /usr/local/bin cli/cli
```

既存のバイナリを上書きする

```sh
x eget use --force fzf
```

## 使用方法

```sh
x eget use [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--to` |  | ターゲットディレクトリ (デフォルト ~/.local/bin) |
| `-t`, `--tag` |  | リリースのバージョンタグを指定する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--force` | 既存のファイルを上書きする |
