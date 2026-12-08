---
url: /pl/mod/dnf.md
---
# x dnf

Ulepszenia polecenia dnf

## Przykłady

Użyj interaktywnej aplikacji, aby wyszukać wszystkie dostępne pakiety

```sh
x dnf
```

Ustaw źródło lustra dnf na lustro Aliyun

```sh
x dnf mirror set ali
```

Wypisz dostępne źródła lustrzane

```sh
x dnf mirror ls
```

Zainstaluj curl za pomocą dnf

```sh
x dnf install curl
```

Ustaw proxy używane przez dnf

```sh
x dnf proxy use http://127.0.0.0:8888
```
## Wprowadzenie



Celem modułu dnf jest poprawa wrażeń użytkownika podczas korzystania z dnf w wierszu poleceń. Przejawia się to przede wszystkim w następujących aspektach:


1. Interaktywny interfejs:
    - Udostępnia wspierane przez system interaktywne listy do instalowania pakietów, pomagając użytkownikom wygodnie wyszukiwać pakiety i ograniczając błędy przy wpisywaniu.
    - Dla wybranych pakietów użytkownicy mogą wybrać między innymi instalacją, reinstalacją lub wyświetleniem informacji.
2. Zmiana źródła mirror: polecenie `dnf mirror` umożliwia szybkie zastąpienie źródła mirror dnf odpowiednim, upraszczając żmudną konfigurację i tym samym zwiększając prędkość pobierania pakietów. (Obecnie obsługiwane są tylko Fedora i CentOS, w planach jest wsparcie dla kolejnych dystrybucji).
3. Użycie proxy: moduł udostępnia polecenie proxy, które daje użytkownikom większą swobodę w zarządzaniu ustawieniami proxy dla dnf.
4. Polecenia wymagające uprawnień roota zostały opakowane przy użyciu modułu sudo, dzięki czemu nie trzeba wpisywać prefiksu sudo, a wszystkie polecenia mają postać `x dnf {subcmd}`. Oczywiście użytkownicy bez uprawnień roota nadal muszą podać hasło sudo przy wykonywaniu tych poleceń.

## Użycie

```sh
x dnf [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podpolecenia lub opcje `dnf` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dnf fz](/pl/mod/dnf/fz.md) | Użyj fzf jako interaktywnego interfejsu, aby wybrać aplikacje, które chcesz zainstalować |
| [x dnf install](/pl/mod/dnf/install.md) | Zainstaluj aplikacje za pomocą dnf |
| [x dnf mirror](/pl/mod/dnf/mirror.md) | Ustawianie lustra dnf dla Debiana/Ubuntu |
| [x dnf proxy](/pl/mod/dnf/proxy.md) | Wyświetl lub zmień bieżący proxy używany przez dnf |
