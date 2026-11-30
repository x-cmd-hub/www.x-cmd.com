---
url: /ja/mod/eget/download.md
---
# x eget download

バイナリをダウンロードしてインストール — 既定の動作。サブコマンドは省略できます（`x eget <repo>`）

## 使用例

既定のバイナリをカレントディレクトリにダウンロード

```sh
x eget BurntSushi/ripgrep
```

指定したディレクトリにダウンロード

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

指定したバージョンをダウンロード

```sh
x eget --tag v2.42.1 cli/cli
```

クロスプラットフォームダウンロード

```sh
x eget --system linux/amd64 cli/cli
```

ダウンロードのみ、展開は行わない

```sh
x eget --download-only cli/cli
```

## 使用方法

```sh
x eget download [OPTIONS] [FLAGS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--to` |  | インストール先ディレクトリ（デフォルト: カレントディレクトリ） |
| `-t`, `--tag` |  | バージョンのタグを指定する |
| `-s`, `--system` |  | 対象プラットフォームを指定する（例: linux/amd64、darwin/arm64） |
| `--speed-limit` |  | ストール判定しきい値 (バイト/秒); N 秒間これを下回った場合は中断し、ミラー経由で再試行する (デフォルト 50000) |
| `--speed-time` |  | ミラーへ切り替えるまでの持続的な低速の秒数 (デフォルト 5) |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--download-only` | アーカイブを tmp にダウンロードするだけで、展開しない |
| `--source` | プリビルトバイナリではなくソースの tarball をダウンロードする |
| `--pre-release` | プレリリース版を許可する |
| `--forge` | forge を指定する (github / gitlab / codeberg) |
| `-q`, `--quiet` | 静音モード |
| `--no-verify` | SHA-256 の検証をスキップする |
| `--no-mirror` | eget のホスティングを無効化し、常に直接ダウンロードする |
