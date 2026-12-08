---
url: /pl/mod/gcal.md
---
# x gcal

Ten moduł rozszerzeń zapewnia opakowanie wokół GNU gcal, ułatwiając konfigurację i dostosowanie zachowania, a jednocześnie rozszerzając jego funkcjonalność.

## Przykłady

Uruchom konfigurację interaktywną, aby ustawić kod kraju i format kalendarza

```sh
x gcal --init
```

Wyświetl kalendarz na bieżący miesiąc.

```sh
x gcal
```

Wyświetl kalendarz na rok 2025.

```sh
x gcal 2025
```

Wypisz wszystkie obsługiwane kody krajów dla świątecznych

```sh
x gcal cc
```

Skonfiguruj kalendarz, aby używał oficjalnych świąt chińskich

```sh
x gcal --cfg cc=CN
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gcal -hh](/pl/mod/gcal/-hh.md) | Wyświetl rozszerzoną pomoc i zamknij program |
| [x gcal -L](/pl/mod/gcal/-L.md) | Wyświetl licencję oprogramowania i zamknij program |
| [x gcal -V](/pl/mod/gcal/-V.md) | Wyświetl informacje o wersji i zamknij program |
| [x gcal -p](/pl/mod/gcal/-p.md) | Kieruj wyjście przez zewnętrzny pager `less` |
| [x gcal init](/pl/mod/gcal/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x gcal cfg](/pl/mod/gcal/cfg.md) | Zarządzaj plikami konfiguracji i preferencjami, takimi jak kod kraju i typ kalendarza |
| [x gcal cur](/pl/mod/gcal/cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x gcal cc](/pl/mod/gcal/cc.md) | Pokaż obsługiwane kody krajów dla konfiguracji świątecznych |
| [x gcal --runmain](/pl/mod/gcal/--runmain.md) | Wykonaj polecenie gcal bezpośrednio (najpierw użyty zostanie gcal zainstalowany w systemie, w przeciwnym razie gcal dostarczony przez pixi exec). |
