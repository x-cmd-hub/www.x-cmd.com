---
url: /ja/mod/gh/browse.md
---
# x gh browse

GitHub のソースをウェブブラウザで開く

## 使用例

ブラウザでカレントディレクトリの GitHub リポジトリを開く

```sh
x gh browse
```

ブラウザで指定した &lt;owner&gt;/&lt;repo&gt; の GitHub リポジトリを開く

```sh
x gh browse --repo <owner>/<repo>
```

ブラウザで指定した &lt;owner&gt;/&lt;repo&gt; の GitHub リポジトリの &lt;issue-number&gt; issue を開く

```sh
x gh browse --repo <owner>/<repo> <issue-number>
```

## 使用方法

```sh
x gh browse|b <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue またはプルリクエストの番号 |
