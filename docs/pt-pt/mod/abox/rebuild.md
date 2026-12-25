---
url: /pt-pt/mod/abox/rebuild.md
---
# x abox rebuild

Reconstruir a imagem abox a partir da base ubuntu, ignorando a cache


::: tip Instala curl, jq, sqlite3, git, openssh, tmux, doas e --xenv instala claude-code, codex, opencode.
--no-cache força as camadas do apt e as instalações do xenv a serem executadas novamente de raiz.
:::


## Exemplos

Forçar a reconstrução da imagem abox

```sh
x abox rebuild
```

## Utilização

```sh
x abox rebuild
```