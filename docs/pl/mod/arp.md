---
url: /pl/mod/arp.md
---
# x arp

Ten moduł służy do wyświetlania tablicy pamięci podręcznej ARP systemu lokalnego i obsługuje trzy formaty wyjścia: CSV, TSV oraz aplikację TUI.

Informacje nagłówkowe dla TSV/CSV to: ip, mac, if, suspicious, scope, type

## Przykłady

To jest równoważne 'x arp --auto'. W tym trybie tryb interaktywny jest uruchamiany, jeśli standardowe wyjście jest podłączone do terminala (tty); w przeciwnym razie wyjście ma format TSV.

```sh
x arp
```

Wyświetl wszystkie tabele ARP, w tym wpisy w stanie niekompletnym

```sh
x arp --all
```

Nie wyświetlaj informacji o producencie lub organizacji powiązanych z adresem MAC

```sh
x arp --no-vendor
```

Wyświetl tabelę pamięci podręcznej ARP w formacie csv

```sh
x arp --csv
```

Wyświetl tabelę pamięci podręcznej ARP w formacie tsv

```sh
x arp --tsv
```

Przejrzyj tabelę pamięci podręcznej ARP za pomocą aplikacji tui

```sh
x arp --app
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x arp ls](/pl/mod/arp/ls.md) | Pobieranie tabeli ARP |
