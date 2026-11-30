---
url: /ja/mod/cd/--history.md
---
# x cd --history

履歴の管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | すべての履歴パスを一覧表示する |
| [x cd --history top](#x-cd-history-top) | 指定したパスを履歴の先頭に追加する |
| [x cd --history rm](#x-cd-history-rm) | 履歴から指定したパスを削除する |
| [x cd --history head](#x-cd-history-head) | 履歴の先頭数行を標準出力に表示する |
| [x cd --history clear](#x-cd-history-clear) | 履歴を消去する |
| [x cd --history trim](#x-cd-history-trim) | 履歴を整理し、無効なパスの記録を取り除く |
| [x cd --history which](#x-cd-history-which) | 現在の履歴ファイルの場所を取得する |


### x cd --history ls

すべての履歴パスを一覧表示する


- **使用方法**:

```sh
x cd --history ls
```

### x cd --history top

指定したパスを履歴の先頭に追加する


- **使用方法**:

```sh
x cd --history top <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ディレクトリパス |


### x cd --history rm

履歴から指定したパスを削除する


- **使用方法**:

```sh
x cd --history rm <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | ディレクトリパス |


### x cd --history head

履歴の先頭数行を標準出力に表示する


- **使用方法**:

```sh
x cd --history head <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 行数 |


### x cd --history clear

履歴を消去する


- **使用方法**:

```sh
x cd --history clear
```

### x cd --history trim

履歴を整理し、無効なパスの記録を取り除く


- **使用方法**:

```sh
x cd --history trim
```

### x cd --history which

現在の履歴ファイルの場所を取得する


- **使用方法**:

```sh
x cd --history which
```