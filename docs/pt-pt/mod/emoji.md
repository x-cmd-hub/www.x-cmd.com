---
url: /pt-pt/mod/emoji.md
---
# x emoji

Listar emojis

## Exemplos

Exemplo: ver todos os emojis numa aplicação interativa

```sh
x emoji
```

Exemplo: listar todos os emojis

```sh
x emoji ls
```

Exemplo: listar os emojis do grupo smileys/face-smiling

```sh
x emoji ls smileys face-smiling
```

Exemplo: listar os emojis do grupo smileys em formato CSV

```sh
x emoji ls smileys --csv
```

Exemplo: listar os emojis em formato de tabela

```sh
x emoji ls --table
```

Exemplo: listar todos os grupos de emojis

```sh
x emoji ls --group
```

Exemplo: atualizar o pacote de recursos de emojis local

```sh
x emoji update
```

Exemplo: ver o caminho do cache de recursos de emojis

```sh
x emoji which
```
## Introdução



O módulo emoji serve para exibir expressões de emoji.


1. Exibir emojis num app TUI:
  - Os utilizadores podem encontrar emojis correspondentes buscando interativamente por palavras-chave de emoji no terminal.
  - Ou filtrar por tipo de emoji dentro das categorias usando a tecla de atalho `f`.
2. Exibir emojis por categoria: os utilizadores podem usar o parâmetro `--group` para ver todos os emojis agrupados.



## Usar com o recurso de tema



Com o recurso de emojis do tema, os utilizadores podem adicionar emojis divertidos ao prompt do tema, por exemplo
```
# Por exemplo, adicionar futebol
x theme feature use emoji "⚽️ "
```

Para mais detalhes, vê a [introdução do tema sobre emoji](/pt-pt/theme/emoji.md).

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x emoji ls](/pt-pt/mod/emoji/ls.md) | Apresentar emoji |
| [x emoji update](/pt-pt/mod/emoji/update.md) | Atualizar o pacote de recursos de emojis local |
| [x emoji which](/pt-pt/mod/emoji/which.md) | Ver o caminho do cache do pacote de recursos de emojis |
