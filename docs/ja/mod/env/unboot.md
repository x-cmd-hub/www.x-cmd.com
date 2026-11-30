---
url: /ja/mod/env/unboot.md
---
# x env unboot

`env boot` コマンドが注入した環境変数を消去する

## 使用例

`env boot` コマンドが java に対して注入した環境変数をクリアする

```sh
x env unboot java
```

## 使用方法

```sh
x env unboot <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | pkg アプリケーションとそのバージョン、形式: &lt;パッケージ名&gt;=&lt;バージョン番号&gt; |
