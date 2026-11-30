---
url: /ja/mod/env/boot.md
---
# x env boot

指定した pkg アプリケーションに対応する環境変数を注入します。例えば java の JAVA_HOME

## 使用例

JAVA_HOME などの java 用の環境変数を注入する

```sh
x env boot java
```

## 使用方法

```sh
x env boot <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | pkg アプリケーションとそのバージョン、形式: &lt;パッケージ名&gt;=&lt;バージョン番号&gt; |
