---
url: /pl/mod/bwh/iso.md
---
# x bwh iso

Zarządzaj obrazami ISO swojej VPS.

## Przykłady

Wyświetl i przedstaw informacje o zainstalowanym obrazie.

```sh
x bwh iso
```

Wyświetl informacje o aktualnie zainstalowanym obrazie

```sh
x bwh iso current
```

Ustaw obraz ISO do rozruchu na ubuntu-20.04-x86_64

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | Wyświetl informacje o bieżącym lustrze |
| [x bwh iso ls](#x-bwh-iso-ls) | Wyświetl listę dostępnych systemów operacyjnych |
| [x bwh iso unmount](#x-bwh-iso-unmount) | Usuwa obraz ISO i konfiguruje VM do uruchamiania z głównego magazynu. |
| [x bwh iso mount](#x-bwh-iso-mount) | Ustawia obraz ISO, z którego nastąpi rozruch. |


### x bwh iso current

Wyświetl informacje o bieżącym lustrze


- **Użycie**:

```sh
x bwh iso current
```

### x bwh iso ls

Wyświetl listę dostępnych systemów operacyjnych


- **Użycie**:

```sh
x bwh iso ls
```

### x bwh iso unmount

Usuwa obraz ISO i konfiguruje VM do uruchamiania z głównego magazynu.


- **Użycie**:

```sh
x bwh iso unmount
```

### x bwh iso mount

Ustawia obraz ISO, z którego nastąpi rozruch.


- **Użycie**:

```sh
x bwh iso mount
```