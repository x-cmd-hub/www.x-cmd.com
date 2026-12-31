---
url: /pt-br/mod/abox/rebuild.md
---
# x abox rebuild

Reconstruir a imagem abox a partir da base ubuntu ignorando o cache


::: tip Instala curl, jq, sqlite3, git, openssh, tmux, doas e --xenv instala claude-code, codex, opencode.
--no-cache força as camadas do apt e as instalações do xenv a serem executadas novamente do zero.
:::


## Exemplo

Forçar a reconstrução da imagem abox

```sh
x abox rebuild
```

## Uso

```sh
x abox rebuild
```