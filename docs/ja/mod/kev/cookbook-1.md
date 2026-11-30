---
url: /ja/mod/kev/cookbook-1.md
---

# x kev - 既知の悪用済み脆弱性 (KEV) を調べるツール

## はじめに

`x kev` モジュールは、既知の悪用済み脆弱性 (Known Exploited Vulnerabilities, KEV) のカタログを調べるためのコマンドラインツールです。主な機能は 2 つあり、すべての KEV 脆弱性を一覧表示することと、上位 N 件の KEV 脆弱性を一覧表示することです。

## 使い方

`x kev` モジュールは次のサブコマンドに対応しています。

### `ls` コマンド

KEV カタログ内のすべての脆弱性を一覧表示します。

```bash
x kev ls
```

このコマンドは KEV カタログ内のすべての脆弱性情報を出力します。

### `top` コマンド

KEV カタログの上位 N 件の脆弱性を一覧表示します。

```bash
x kev top <number>
```

`<number>` は一覧表示する脆弱性の件数です。たとえば上位 100 件を表示するには次のようにします:

```bash
x kev top 100
```

このコマンドは KEV カタログの上位 N 件の脆弱性情報を出力します。

## 使用例

`x kev` モジュールの使用例を示します:

::::ul
:::li すべての KEV 脆弱性を一覧表示する
```bash
x kev ls
```
このコマンドは KEV カタログ内のすべての脆弱性を一覧表示します。
:::

:::li 上位 100 件の KEV 脆弱性を一覧表示する
```bash
x kev top 100
```
このコマンドは KEV カタログで最も影響が大きい 100 件の脆弱性を一覧表示します。
:::
::::

::: tip
KEV カタログは CISA (Cybersecurity and Infrastructure Security Agency) の提供のもので、実際に悪用されたことが確認されている脆弱性の情報を含んでいます。
:::

## 詳細情報

詳しくはホームページ [https://x-cmd.com](https://x-cmd.com) をご覧ください。
