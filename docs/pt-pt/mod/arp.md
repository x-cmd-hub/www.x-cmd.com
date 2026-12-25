---
url: /pt-pt/mod/arp.md
---
# x arp

Este módulo é usado para mostrar a tabela de cache ARP do sistema local e suporta três formatos de saída: CSV, TSV e aplicação TUI.

As informações de cabeçalho para TSV/CSV são: ip, mac, if, suspicious, scope, type

## Exemplos

Isto equivale a 'x arp --auto'. Neste modo, é iniciado o modo interativo se a saída padrão estiver ligada a um terminal (tty); caso contrário, a saída é em formato TSV.

```sh
x arp
```

Mostrar todas as tabelas ARP, incluindo entradas num estado incompleto

```sh
x arp --all
```

Não mostrar as informações do fabricante ou da organização associadas ao endereço MAC

```sh
x arp --no-vendor
```

Mostrar a tabela de cache ARP no formato csv

```sh
x arp --csv
```

Mostrar a tabela de cache ARP no formato tsv

```sh
x arp --tsv
```

Consultar a tabela de cache ARP com a aplicação tui

```sh
x arp --app
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x arp ls](/pt-pt/mod/arp/ls.md) | A obter a tabela ARP |
