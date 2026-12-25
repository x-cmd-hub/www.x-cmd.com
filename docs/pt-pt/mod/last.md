---
url: /pt-pt/mod/last.md
---
# x last

Comando `last` melhorado com múltiplos formatos de saída e filtragem.

Mostra registos de entrada e saída, reinícios do sistema e duração da sessão.

Suporta os formatos CSV e JSON, interface interativa e visualização em árvore.



No modo TTY, --all e --login usam um seletor interativo para facilitar a seleção.

## Exemplos

Apresentação interativa (TTY predefinido) / formato CSV (com pipe)

```sh
x last
```

Mostrar os registos de login em formato JSON

```sh
x last --json
```

Mostrar os registos de login em formato CSV

```sh
x last --csv
```

Mostrar apenas os registos de reinício do sistema

```sh
x last --reboot
```

Visualização em árvore dos registos de login (agrupados por reinício)

```sh
x last --tree
```

Mostrar apenas os registos de login de utilizadores (excluir reinícios)

```sh
x last --login
```

## Utilização

```sh
x last
```