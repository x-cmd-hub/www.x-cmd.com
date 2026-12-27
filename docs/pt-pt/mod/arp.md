---
url: /pt-pt/mod/arp.md
---
# x arp

Este módulo é usado para exibir a tabela de cache ARP do sistema local e oferece suporte a três formatos de saída: CSV, TSV e aplicativo TUI.

As informações de cabeçalho para TSV/CSV são: ip, mac, if, suspicious, scope, type

## Exemplos

Isto equivale a 'x arp --auto'. Neste modo, o modo interativo é iniciado se a saída padrão estiver conectada a um terminal (tty); caso contrário, a saída é em formato TSV.

```sh
x arp
```

Exibir todas as tabelas ARP, incluindo entradas em um estado incompleto

```sh
x arp --all
```

Não exibir as informações do fabricante ou da organização associadas ao endereço MAC

```sh
x arp --no-vendor
```

Exibir a tabela de cache ARP no formato csv

```sh
x arp --csv
```

Exibir a tabela de cache ARP no formato tsv

```sh
x arp --tsv
```

Consultar a tabela de cache ARP com o aplicativo tui

```sh
x arp --app
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x arp ls](/pt-pt/mod/arp/ls.md) | Recuperando a tabela ARP |
