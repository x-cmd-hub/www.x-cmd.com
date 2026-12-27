---
url: /pt-pt/mod/eget/upgrade.md
---
# x eget upgrade

Atualizar os binários instalados com use para o release mais recente (o cache snap significa que 'use' repetido não atualiza automaticamente)


::: tip `x eget use <name>` NÃO verifica atualizações automaticamente — após a primeira instalação, chamadas repetidas sempre atingem o cache snap, sem nenhuma rede.
Para obter o release mais recente você precisa executar explicitamente `x eget upgrade`.

Um `x eget upgrade` puro (sem argumentos, sem --all) retorna erro para evitar erros de uso — passe um nome ou --all.

`update` é um apelido de `upgrade` (eget não tem índice de pacotes, então os dois são sinônimos).
:::


## Exemplos

Pré-visualizar todos os binários atualizáveis (sem alterações no sistema de arquivos)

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
| `--dry-run` | Mostrar apenas a comparação atual→mais recente; não baixar nem substituir arquivos |
