---
url: /ja/mod/cb/cookbook-1.md
---

# Codeberg 入門

## Codeberg について

Codeberg の歴史を紹介する

中国からは Codeberg にアクセスできる


## Codeberg のいくつかの問題点

::::ul
:::li 時々アクセスできない
:::li Discussion がない
:::

::: tip
Codeberg の Action はデフォルトでは有効になっていませんが、利用者が有効化の依頼を出すことはできます。
:::


:::
::::

## Codeberg CLI

::::ul
:::li Codeberg は forgejo の構成を土台に運営されているサイトで、x-cmd はすでに forgejo と gitea 向けの CLI を提供している。
:::li そこで fjo モジュールの上に Codeberg 向けのモジュールをラップした -- [cb モジュール](/ja/mod/cb.md)
:::li 一方で概念設計は GitHub に似ており、x-cmd の cb モジュールと gh モジュールにも一定の類似性があるため、利用者は問題なく移行できます。
:::

:::
:::
::::
