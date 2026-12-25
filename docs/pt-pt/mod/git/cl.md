---
url: /pt-pt/mod/git/cl.md
---
# x git cl

Clonagem leve, ignora os ficheiros grandes do LFS (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` é uma versão leve de `clone` e define GIT_LFS_SKIP_SMUDGE=1 para ignorar os ficheiros LFS.
Boa para navegar rapidamente pelo código do repositório sem ficheiros grandes.

Usa `clone` para uma clonagem completa (incluindo ficheiros LFS).
:::


## Exemplos

Exemplo: clonagem leve de um repositório do GitHub, ignorar LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## Utilização

```sh
x git cl <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho ou URL do repositório (tem suporte aos atalhos :gh/:gt/:gl) |
| `#2` | diretório |
