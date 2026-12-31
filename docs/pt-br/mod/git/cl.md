---
url: /pt-br/mod/git/cl.md
---
# x git cl

Clonagem leve, ignora os arquivos grandes do LFS (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` é uma versão leve de `clone` e define GIT_LFS_SKIP_SMUDGE=1 para ignorar os arquivos LFS.
Bom para navegar rapidamente pelo código do repositório sem arquivos grandes.

Use `clone` para clonagem completa (incluindo arquivos LFS).
:::


## Exemplo

Exemplo: clonagem leve de um repositório do GitHub, ignorar LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## Uso

```sh
x git cl <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho ou URL do repositório (suporta atalhos :gh/:gt/:gl) |
| `#2` | diretório |
