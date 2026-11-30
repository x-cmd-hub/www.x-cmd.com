---
url: /ja/mod/eget/cache.md
---
# x eget cache

eget のキャッシュをまとめて管理（生アーカイブ＋展開済み snap バイナリ）


::: tip eget は 2 つのキャッシュを保持する:
- `cache/<owner>--<repo>/<version>/<asset>` — ダウンロードした生のアーカイブ。SHA-256 で検証される。
  - `snap/<owner>--<repo>/<version>/bin/<binary>` — 展開済みでそのまま実行できるバイナリ。

`snap` / `use` / `upgrade` は snap キャッシュを共有し、`download` は既定でアーカイブキャッシュを使う。
:::

::: tip `clear` は別の規則を使う: アーカイブはリポジトリごとに N バージョンを保持する（既定で 5）。snap は `.default-version`（アクティブなバイナリ）のみ保持する。
snap の既定バージョンは `clear` から保護されている。完全に削除するには `rm <owner/repo>` か `purge` を使う。
:::


## 使用例

すべてのキャッシュエントリを一覧表示（KIND / REPO / VERSION / BYTES 列）

```sh
x eget cache ls
```

3 つのキャッシュ (archive / snap / use list) のパスとサイズを表示

```sh
x eget cache info
```

クリア: archive はリポジトリごとに 5 バージョンを保持; snap は .default-version のみ保持

```sh
x eget cache clear 5
```

リポジトリの archive + snap キャッシュを削除

```sh
x eget cache rm jqlang/jq
```

URL で削除（owner/repo と同じ）

```sh
x eget cache rm https://github.com/jqlang/jq
```

すべて消去（取り消せません）

```sh
x eget cache purge
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | archive + snap キャッシュのエントリを一覧表示（TSV: KIND / REPO / VERSION / BYTES / PATH） |
| [x eget cache info](#x-eget-cache-info) | 3 つのキャッシュのパスとサイズを表示 |
| [x eget cache clear](#x-eget-cache-clear) | 古いバージョンを剪定（archive はリポジトリあたり N 件、既定は 5; snap は .default-version を保持） |
| [x eget cache purge](#x-eget-cache-purge) | 両方のキャッシュを消去（取り消せません） |
| [x eget cache rm](#x-eget-cache-rm) | 両方のキャッシュから 1 つのリポジトリを削除 |


### x eget cache ls

archive + snap キャッシュのエントリを一覧表示（TSV: KIND / REPO / VERSION / BYTES / PATH）


- **使用例**:

すべてのキャッシュエントリを一覧表示

```sh
x eget cache ls
```

先頭のいくつかのエントリを表示

```sh
x eget cache ls | head
```

- **使用方法**:

```sh
x eget cache ls
```

### x eget cache info

3 つのキャッシュのパスとサイズを表示


- **使用例**:

archive / snap / use list のパスとサイズを表示

```sh
x eget cache info
```

- **使用方法**:

```sh
x eget cache info
```

### x eget cache clear

古いバージョンを剪定（archive はリポジトリあたり N 件、既定は 5; snap は .default-version を保持）


- **使用例**:

クリア: archive はリポジトリごとに 5 バージョンを保持; snap は .default-version のみ保持

```sh
x eget cache clear 5
```

すべてのアーカイブを削除、snap は .default-version のみ保持

```sh
x eget cache clear 0
```

- **使用方法**:

```sh
x eget cache clear
```

### x eget cache purge

両方のキャッシュを消去（取り消せません）


- **使用例**:

すべて消去（取り消せません。次の use/snap で再ダウンロードされます）

```sh
x eget cache purge
```

- **使用方法**:

```sh
x eget cache purge
```

### x eget cache rm

両方のキャッシュから 1 つのリポジトリを削除


- **使用例**:

owner/repo で削除

```sh
x eget cache rm jqlang/jq
```

URL で削除（owner/repo と同じ）

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **使用方法**:

```sh
x eget cache rm
```