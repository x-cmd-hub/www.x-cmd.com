---
url: /pl/mod/bwh/snapshot.md
---
# x bwh snapshot

Zarządzaj migawkami swojej VPS.

## Przykłady

Wypisuje wszystkie dostępne migawki bieżącej VPS.

```sh
x bwh snapshot list
```

Tworzy nową migawkę z podanym opisem.

```sh
x bwh snapshot create <description>
```

Usuwa wskazany migawkę.

```sh
x bwh snapshot delete <fileName>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | Utwórz migawkę. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | Pobierz listę migawek. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | Usuń migawkę na podstawie nazwy pliku. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | Przywróć migawkę na podstawie nazwy pliku. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | Ustaw lub usuń atrybut sticky. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | Wyłącza możliwość ustawiania i usuwania właściwości sticky |
| [x bwh snapshot export](#x-bwh-snapshot-export) | Generuje token, za pomocą którego migawkę można przenieść do innej instancji. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | Importuje migawkę z innej instancji zidentyfikowanej przez VEID i token. |


### x bwh snapshot create

Utwórz migawkę.


- **Użycie**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

Pobierz listę migawek.


- **Użycie**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

Usuń migawkę na podstawie nazwy pliku.


- **Użycie**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

Przywróć migawkę na podstawie nazwy pliku.


- **Użycie**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

Ustaw lub usuń atrybut sticky.


- **Użycie**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

Wyłącza możliwość ustawiania i usuwania właściwości sticky


- **Użycie**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

Generuje token, za pomocą którego migawkę można przenieść do innej instancji.


- **Użycie**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

Importuje migawkę z innej instancji zidentyfikowanej przez VEID i token.


- **Użycie**:

```sh
x bwh snapshot import
```