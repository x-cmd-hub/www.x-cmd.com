---
url: /ja/mod/skill/dir.md
---
# x skill dir

指定した skill ディレクトリを要約して一覧表示

## 使用例

例: 指定したディレクトリの skill を一覧表示

```sh
x skill dir ls --ws /path/to/test
```

例: ワークスペースの skill ディレクトリ情報を要約

```sh
x skill dir sum --ws /path/to/test
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x skill dir ls](#x-skill-dir-ls) | 指定したディレクトリの skill を一覧表示 |
| [x skill dir sum](#x-skill-dir-sum) | skill ディレクトリ情報を要約 |


### x skill dir ls

指定したディレクトリの skill を一覧表示


- **使用例**:

例: 指定したディレクトリの skill を一覧表示

```sh
x skill dir ls --ws /path/to/test
```

- **使用方法**:

```sh
x skill dir ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ws` | ディレクトリパス |


### x skill dir sum

skill ディレクトリ情報を要約


- **使用例**:

例: ワークスペースの skill ディレクトリ情報を要約

```sh
x skill dir sum --ws /path/to/test
```

- **使用方法**:

```sh
x skill dir sum [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--ws` | ディレクトリパス |
