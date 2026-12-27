---
url: /pt-pt/mod/last.md
---
# x last

Comando `last` aprimorado com múltiplos formatos de saída e filtragem.

Mostra registros de entrada e saída, reinicializações do sistema e duração da sessão.

Suporta formatos CSV, JSON, interface interativa e visualização em árvore.



No modo TTY, --all e --login usam um seletor interativo para facilitar a seleção.

## Exemplos

Exibição interativa (TTY padrão) / formato CSV (com pipe)

```sh
x last
```

Exibir os registros de login em formato JSON

```sh
x last --json
```

Exibir os registros de login em formato CSV

```sh
x last --csv
```

Mostrar apenas os registros de reinicialização do sistema

```sh
x last --reboot
```

Visualização em árvore dos registros de login (agrupados por reinicialização)

```sh
x last --tree
```

Mostrar apenas os registros de login de usuários (excluir reinicializações)

```sh
x last --login
```

## Utilização

```sh
x last
```