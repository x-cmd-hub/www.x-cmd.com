---
url: /ja/mod/git/ci.md
---
# x git ci

リポジトリの変更を記録し、必要に応じて AI がコミットメッセージを生成します


::: tip `-m` を付けない場合、`git diff` から Conventional Commits 準拠のコミットメッセージを
AI が自動生成します。

`-m` を付けた場合は指定したメッセージを使用します。その他の引数はネイティブの `git commit` に

そのまま渡されます。
:::


## 使用例

例: AI でコミットメッセージを自動生成（git diff に基づく）

```sh
x git ci
```

例: 指定したメッセージでコミット

```sh
x git ci -m 'feat: add user login'
```

例: -m と --author を併用

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## 使用方法

```sh
x git ci|commit <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `git commit` のオプションを拡張します（--amend、--author、-S など） |
