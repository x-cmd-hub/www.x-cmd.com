---
url: /ja/mod/gh/repo-topic.md
---
# x gh repo topic

リポジトリのトピック管理

## 使用例

x-cmd/x-cmd リポジトリのすべてのトピックを表示する

```sh
x gh repo topic add -r user/x-cmd bug
```

x-cmd リポジトリに bug というトピックを追加します

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | リポジトリのすべてのトピックを表示する |
| [x gh repo topic add](#x-gh-repo-topic-add) | リポジトリにトピックを追加する |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | リポジトリのすべてのトピックを置き換える |


### x gh repo topic ls

リポジトリのすべてのトピックを表示する


- **使用方法**:

```sh
x gh repo topic ls
```

### x gh repo topic add

リポジトリにトピックを追加する


- **使用方法**:

```sh
x gh repo topic add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリに追加するトピック（, で区切り） |


### x gh repo topic replace

リポジトリのすべてのトピックを置き換える


- **使用方法**:

```sh
x gh repo topic replace <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリで置き換えるトピック（, で区切り） |
