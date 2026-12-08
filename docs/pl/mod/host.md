---
url: /pl/mod/host.md
---
# x host

Zarządzaj lokalnymi mapowaniami nazw hostów na adresy IP za pomocą pliku /etc/hosts.

Zapewnia bezpieczną edycję z automatycznym tworzeniem kopii zapasowej i obsługą uprawnień sudo.


::: tip Użyj 'x host' lub 'x host app' do interaktywnego wyświetlania z paginacją
Użyj 'x host cat' do pełnego wyjścia w skryptach potokowych

Edycja wymaga uprawnień sudo dla /etc/hosts
:::


## Przykłady

Przykład: Wyświetl hosty z paginacją uwzględniającą TTY

```sh
x host
```

Przykład: wyświetl wszystkie mapowania nazw hostów (przyjazne dla potoków)

```sh
x host cat
```

Przykład: Pobierz adres IP dla localhost

```sh
x host get localhost
```

Przykład: Dodaj mapowanie lokalnej domeny deweloperskiej

```sh
x host ed myapp.local=192.168.1.100
```

Przykład: Usuń mapowanie nazwy hosta

```sh
x host ed -myapp.local
```

Przykład: Interaktywna wyszukiwarka rozmyta hostów

```sh
x host fz
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x host cat](/pl/mod/host/cat.md) | Wyświetl zawartość pliku hostów |
| [x host get](/pl/mod/host/get.md) | Pobierz adres IP na podstawie nazwy hosta |
| [x host ed](/pl/mod/host/ed.md) | Edytuj wpisy pliku hostów |
| [x host fz](/pl/mod/host/fz.md) | Interaktywne wyszukiwanie rozmyte hostów |
| [x host app](/pl/mod/host/app.md) | Wyświetl hosty z paginacją uwzględniającą TTY |
