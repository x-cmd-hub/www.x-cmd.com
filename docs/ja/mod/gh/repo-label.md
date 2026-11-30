---
url: /ja/mod/gh/repo-label.md
---
# x gh repo label

リポジトリの Issue ラベル管理

## 使用例

x-cmd/x-cmd リポジトリのすべてのラベルを表示する

```sh
x gh repo label ls -r x-cmd/x-cmd
```

x-cmd/x-cmd に "enhancement" ラベルを作成する

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

x-cmd/x-cmd から "enhancement" ラベルを削除する

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | リポジトリのすべてのラベルを表示する |
| [x gh repo label create](#x-gh-repo-label-create) | リポジトリ用のラベルを作成する |
| [x gh repo label edit](#x-gh-repo-label-edit) | リポジトリのラベルを更新する |
| [x gh repo label rm](#x-gh-repo-label-rm) | リポジトリのラベルを削除する |


### x gh repo label ls

リポジトリのすべてのラベルを表示する


- **使用方法**:

```sh
x gh repo label ls
```

### x gh repo label create

リポジトリ用のラベルを作成する


- **使用方法**:

```sh
x gh repo label create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ラベル名 |


### x gh repo label edit

リポジトリのラベルを更新する


- **使用方法**:

```sh
x gh repo label edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ラベル名 |


### x gh repo label rm

リポジトリのラベルを削除する


- **使用方法**:

```sh
x gh repo label rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ラベル名 |
