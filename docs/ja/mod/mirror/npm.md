---
url: /ja/mod/mirror/npm.md
---
# x mirror npm

Javascript/Typescript開発用の npm ミラーを設定する

## 使用例

利用可能な npm ミラーソースを一覧表示する

```sh
x mirror npm ls
```

npm が現在使用しているミラーソースの URL を取得する

```sh
x mirror npm current
```

npm が Alibaba Cloud ミラーソースを使用するように設定する

```sh
x mirror npm set npmmirror
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | 利用可能なミラーソースを一覧表示する |
| [x mirror npm set](#x-mirror-npm-set) | ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する |
| [x mirror npm current](#x-mirror-npm-current) | 現在のミラーソースの URL を取得する |
| [x mirror npm unset](#x-mirror-npm-unset) | ソースを元の公式のものに戻す |


### x mirror npm ls

利用可能なミラーソースを一覧表示する


- **使用方法**:

```sh
x mirror npm ls
```

### x mirror npm set

ミラーソースを設定する。現在 disponívelなミラーソースから選択して設定する


- **使用方法**:

```sh
x mirror npm set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ミラーソースの名前 |


### x mirror npm current

現在のミラーソースの URL を取得する


- **使用方法**:

```sh
x mirror npm current
```

### x mirror npm unset

ソースを元の公式のものに戻す


- **使用方法**:

```sh
x mirror npm unset
```