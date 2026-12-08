---
url: /pl/mod/bwh.md
---
# x bwh

Zarządzaj serwerami VPS BandwagonHost z wiersza poleceń.
## Wprowadzenie



Moduł bwh to moduł CLI dla BandwagonHost, opakowany przez zespół x-cmd w Shell i AWK na podstawie API BandwagonHost, który ma pozwalać zarządzać serwerami VPS na platformie BandwagonHost w lekki i wydajny sposób.



## Główne funkcje


- Jako jeden z modułów x-cmd, moduł bwh oferuje kompletną funkcjonalność gotową do użycia i przyjazne uzupełnianie w wierszu poleceń.
- Moduł bwh stosuje filozofię projektową CLI x-cmd w projektowaniu poleceń, dzięki czemu pozostaje spójny z pozostałymi CLI x-cmd.
- Dzięki systemowi TUI x-cmd udostępnia spójny i przyjazny interfejs interakcji w wierszu poleceń.
- Moduł filtruje i integruje zwrócone informacje, zamieniając je na bardziej czytelną postać, co poprawia wrażenia użytkownika.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bwh current](/pl/mod/bwh/current.md) | Wyświetl lub zmień bieżącą konfigurację VPS. |
| [x bwh --cfg](/pl/mod/bwh/--cfg.md) | Zarządzaj plikiem konfiguracji. |
| [x bwh sshkey](/pl/mod/bwh/sshkey.md) | Zarządzaj kluczami SSH swojej VPS. |
| [x bwh iso](/pl/mod/bwh/iso.md) | Zarządzaj obrazami ISO swojej VPS. |
| [x bwh privateip](/pl/mod/bwh/privateip.md) | Zarządzaj prywatnymi adresami IP swojej VPS. |
| [x bwh info](/pl/mod/bwh/info.md) | Wyświetl szczegółowe informacje o swojej VPS. |
| [x bwh start](/pl/mod/bwh/start.md) | Uruchamia VPS. |
| [x bwh stop](/pl/mod/bwh/stop.md) | Zatrzymuje VPS. |
| [x bwh restart](/pl/mod/bwh/restart.md) | Uruchamia ponownie VPS. |
| [x bwh kill](/pl/mod/bwh/kill.md) | Wymusza zatrzymanie VPS, która nie odpowiada.  Używaj ostrożnie! |
| [x bwh unsuspend](/pl/mod/bwh/unsuspend.md) | Wznowia VPS wstrzymaną z powodu naruszenia zasad. Wymaga `record_id`. |
| [x bwh clonefromexternalserver](/pl/mod/bwh/clonefromexternalserver.md) | Sklonuj serwer z zewnętrznego źródła. |
| [x bwh sethostname](/pl/mod/bwh/sethostname.md) | Ustawia nową nazwę hosta dla swojej VPS. |
| [x bwh setptr](/pl/mod/bwh/setptr.md) | Ustawia nowy wpis PTR (odwrotny DNS) dla adresu IP swojej VPS. |
| [x bwh resetrootpassword](/pl/mod/bwh/resetrootpassword.md) | Generuje i ustawia nowe hasło root dla Twojej VPS. |
| [x bwh reinstall](/pl/mod/bwh/reinstall.md) | Ponownie instaluje system operacyjny na Twojej VPS. |
| [x bwh sh](/pl/mod/bwh/sh.md) | Wykonuje polecenia lub skrypty powłoki na Twojej VPS. |
| [x bwh snapshot](/pl/mod/bwh/snapshot.md) | Zarządzaj migawkami swojej VPS. |
| [x bwh backup](/pl/mod/bwh/backup.md) | Zarządzaj kopiami zapasowymi swojej VPS. |
| [x bwh migrate](/pl/mod/bwh/migrate.md) | Migruje swoją VPS do innej lokalizacji. |
| [x bwh policyviolation](/pl/mod/bwh/policyviolation.md) | Zarządzaj naruszeniami zasad. |
