---
url: /pt-br/mod/git/clone.md
---
# x git clone

Clonagem completa com todas as opções, aplica o gitconfig após clonar


::: tip `clone` é o comando de clonagem completo e suporta todas as opções do `git clone`.
Após clonar, entra automaticamente no diretório e aplica `x git config apply`.

Suporta vários atalhos de URL:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → completado automaticamente com o proprietário padrão
:::


## Uso

```sh
x git clone <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho ou URL do repositório (suporta atalhos :gh/:gt/:gl) |
| `#2` | diretório |
