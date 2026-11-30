---
url: /ja/mod/abox/rebuild.md
---
# x abox rebuild

キャッシュをスキップして ubuntu ベースから abox イメージを再構築する


::: tip curl、jq、sqlite3、git、openssh、tmux、doas を導入し、--xenv で claude-code、codex、opencode を導入します。
--no-cache を指定すると、apt の各層と xenv のインストールをすべて最初からやり直します。
:::


## 使用例

abox イメージを強制的に再構築する

```sh
x abox rebuild
```

## 使用方法

```sh
x abox rebuild
```