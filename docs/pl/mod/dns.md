---
url: /pl/mod/dns.md
---
# x dns

Narzędzia do zarządzania konfiguracją DNS (systemem nazw domenowych).

Wyświetl bieżącą konfigurację DNS, wypisz dostępne serwery DNS

i odśwież pamięć podręczną DNS w systemie.

## Przykłady

Wyświetl bieżącą konfigurację DNS

```sh
x dns
```

Wyświetl szczegółowe bieżące ustawienia DNS

```sh
x dns current
```

Wypisz wszystkie dostępne serwery DNS

```sh
x dns ls
```

Wypisz serwery DNS w formacie JSON

```sh
x dns ls --json
```

Prześlij listę przez potok (automatycznie wraca do TSV, gdy stdout nie jest TTY)

```sh
x dns ls | cat
```

Odśwież pamięć podręczną DNS w systemie

```sh
x dns refresh
```

Przeładuj konfigurację DNS (ponownie ją odczytaj bez zmiany)

```sh
x dns reload
```

Ustaw DNS dla całego systemu (domyślne zachowanie; scutil / wszystkie interfejsy / trójstopniowy fallback w Linuksie)

```sh
x dns set 8.8.8.8 1.1.1.1
```

Ustaw DNS dla konkretnej usługi / połączenia / interfejsu

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

Zapisz bezpośrednio do /etc/resolv.conf (tylko Linux; kontenery, chroot)

```sh
x dns set --file 8.8.8.8
```

Podgląd poleceń bez ich wykonywania

```sh
x dns set --dry-run 8.8.8.8
```

Przywróć DNS całego systemu do DHCP

```sh
x dns reset
```

Przywróć konkretną usługę / połączenie / interfejs do DHCP

```sh
x dns reset Wi-Fi
```

Zapisz bieżący stan DNS jako 'home-router'

```sh
x dns backup home-router
```

Przywróć DNS z kopii zapasowej 'home-router'

```sh
x dns restore home-router
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dns current](/pl/mod/dns/current.md) | Wyświetl informacje o bieżącej konfiguracji DNS |
| [x dns ls](/pl/mod/dns/ls.md) | Wypisz dostępne adresy serwerów DNS |
| [x dns refresh](/pl/mod/dns/refresh.md) | Wyczyść pamięć podręczną odpowiedzi DNS |
| [x dns reload](/pl/mod/dns/reload.md) | Przeładować konfigurację DNS (każ usłudze ponownie odczytać konfigurację) |
| [x dns set](/pl/mod/dns/set.md) | Ustawić serwery DNS (domyślnie dla całego systemu; dla konkretnego celu, jeśli cel podano) |
| [x dns reset](/pl/mod/dns/reset.md) | Przywrócić DNS do ustawień automatycznych / DHCP (dla całego systemu; dla konkretnego celu, jeśli cel podano) |
| [x dns backup](/pl/mod/dns/backup.md) | Zapisz bieżący stan DNS w nazwanej kopii zapasowej |
| [x dns restore](/pl/mod/dns/restore.md) | Przywrócić DNS z wcześniejszej kopii zapasowej |
