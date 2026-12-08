---
url: /pl/mod/pkg.md
---
# x pkg

Zarządzaj wszystkimi pakietami zainstalowanymi przez x, w tym oprogramowaniem, wtyczkami i językami. Obsługuje wyszukiwanie, instalowanie, linkowanie, bootstrap zmiennych środowiskowych i czyszczenie.

## Przykłady

Zainstaluj i wdroż domyślną wersję node

```sh
x pkg add node
```

Wypisz wszystkie wersje java dostępne do pobrania

```sh
x pkg ls -a node
```

Utwórz dowiązania symboliczne plików wykonywalnych shim node v20.11.1 we wspólnym katalogu bin pkg, aby globalnie włączyć node

```sh
x pkg link node v20.11.1
```

Usuń określony pakiet pkg

```sh
x pkg gc node
```

Zaktualizuj informacje o pakiecie oprogramowania pkg

```sh
x pkg update
```

Pobierz sociality domyślnej wersji node

```sh
x pkg sociality get node
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pkg try](/pl/mod/pkg/try.md) | Ustaw określony pakiet do wypróbowania w kontekście bieżącej sesji powłoki |
| [x pkg untry](/pl/mod/pkg/untry.md) | Anuluj pakiet aktualnie testowany w środowisku sesji powłoki |
| [x pkg use](/pl/mod/pkg/use.md) | Ustaw określony pakiet w środowisku globalnym |
| [x pkg unuse](/pl/mod/pkg/unuse.md) | Usuń środowisko, w którym określony pakiet został połączony przez use link |
| [x pkg upgrade](/pl/mod/pkg/upgrade.md) | Zaktualizuj wersję określonego pakietu używanego w środowisku globalnym, domyślnie do wersji 'default' |
| [x pkg add](/pl/mod/pkg/add.md) | Zainstaluj i wdroż określony pakiet |
| [x pkg sociality](/pl/mod/pkg/sociality.md) | Ustaw tryb konfiguracji środowiska (sociality) dla określonego pakietu pkg |
| [x pkg link](/pl/mod/pkg/link.md) | Globalnie włącza pakiet pkg, tworząc dowiązania symboliczne do jego plików wykonywalnych shim we wspólnym katalogu bin pakietu pkg, który jest już w globalnej zmiennej PATH |
| [x pkg path](/pl/mod/pkg/path.md) | Włącza pakiet pkg, dodając jego katalog bin do PATH bieżącego środowiska, działa tylko w bieżącej sesji powłoki |
| [x pkg boot](/pl/mod/pkg/boot.md) | Skonfiguruj wymagane zmienne środowiskowe pakietu, na przykład JAVA_HOME dla java |
| [x pkg unboot](/pl/mod/pkg/unboot.md) | Wyczyść zmienne środowiskowe ustawione przez moduł pkg dla pakietu |
| [x pkg gc](/pl/mod/pkg/gc.md) | Spróbuj poddać recyklingowi pakiety pkg |
| [x pkg update](/pl/mod/pkg/update.md) | Zaktualizuj pliki konfiguracyjne metadanych wszystkich pakietów pkg |
| [x pkg info](/pl/mod/pkg/info.md) | Wyświetl informacje o pakiecie pkg |
| [x pkg which](/pl/mod/pkg/which.md) | Wyświetl ścieżkę pliku bin |
| [x pkg default_version](/pl/mod/pkg/default_version.md) | Wyszukaj domyślną wersję pakietu |
| [x pkg ls](/pl/mod/pkg/ls.md) | Wypisz całe pobrane oprogramowanie |
| [x pkg ll](/pl/mod/pkg/ll.md) | Wypisz wszystkie pakiety dostępne w metadanych |
| [x pkg xbin](/pl/mod/pkg/xbin.md) | Generuj funkcje opakowujące dla pakietów i wyświetlaj ich ścieżki bin |
