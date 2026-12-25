---
url: /pt-pt/mod/eget/upgrade.md
---
# x eget upgrade

Atualizar os binários instalados com use para a release mais recente (a cache snap faz com que repetir 'use' não atualize automaticamente)


::: tip `x eget use <name>` NÃO verifica atualizações automaticamente — após a primeira instalação, as chamadas repetidas acertam sempre na cache snap, sem qualquer acesso à rede.
Para obter a release mais recente, tens de executar explicitamente `x eget upgrade`.

Um `x eget upgrade` simples (sem argumentos, sem --all) devolve um erro para evitar utilizações indevidas — passa um nome ou --all.

`update` é um alias de `upgrade` (o eget não tem índice de pacotes, por isso os dois são sinónimos).
:::


## Exemplos

Pré-visualizar todos os binários atualizáveis (sem alterações no sistema de ficheiros)

```sh
x eget upgrade --dry-run --all
```

Atualizar todos os binários rastreados pelo use

```sh
x eget upgrade --all
```

Atualizar apenas as entradas que correspondem por binname ou owner/repo

```sh
x eget upgrade fzf
```

## Utilização

```sh
x eget upgrade [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome ou owner/repo (correspondência exata em binname; caso contrário, correspondência por substring em owner/repo) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--all` | Atualizar todos os binários rastreados pelo use |
| `--dry-run` | Mostrar apenas a comparação atual→mais recente; não descarregar nem substituir ficheiros |
