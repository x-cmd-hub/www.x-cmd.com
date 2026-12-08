---
url: /pl/mod/bwh/backup.md
---
# x bwh backup

Zarządzaj kopiami zapasowymi swojej VPS.

## Przykłady

Wypisuje wszystkie dostępne kopie zapasowe bieżącej VPS.

```sh
x bwh backup list
```

Kopiuje kopię zapasową zidentyfikowaną przez `<backupToken>` do migawki.

```sh
x bwh backup copytosnapshot <backupToken>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | Pobierz listę automatycznych kopii zapasowych. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Kopiuje kopię zapasową wskazaną przez Backuptoken do przywracalnej migawki. |


### x bwh backup list

Pobierz listę automatycznych kopii zapasowych.


- **Użycie**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Kopiuje kopię zapasową wskazaną przez Backuptoken do przywracalnej migawki.


- **Użycie**:

```sh
x bwh backup copytosnapshot
```