---
url: /pl/start/bsd.md
---

# BSD

🎯 Ten dokument opisuje, jak zainstalować `x-cmd` w systemach `BSD` takich jak `FreeBSD`, `OpenBSD` i `NetBSD`.

:::warning
Obsługa `BSD` przez `x-cmd` jest wciąż w trakcie opracowywania
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

Status: Instalacja przebiega pomyślnie, ale niektóre moduły nie działają poprawnie.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

Status:
- Trzeba rozwiązać problemy z dekompresją poleceniem tar
- OpenBSD używa ksh; na razie nie zapewniamy obsługi na poziomie biblioteki. Automatycznie pobiera przenośny bash jako środowisko uruchomieniowe

## NetBSD

Status: Trzeba przygotować środowisko deweloperskie.

## Najczęściej zadawane pytania

:::details Instalacja przez zdalne wdrożenie SSH {open}
Jeśli łączysz się z maszyną docelową przez ssh, możesz skorzystać ze zdalnej metody instalacji przez ssh.

Zasada działania jest taka sama jak przy instalacji zdalnej przez SSH: dostarczenie pakietu instalacyjnego x-cmd all-in-one do katalogu użytkownika zdalnego serwera przez scp i uruchomienie rozpakowywania oraz automatycznej konfiguracji.
:::
