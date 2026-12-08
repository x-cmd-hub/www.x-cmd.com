---
url: /pl/mod/service.md
---
# x service

Zarzadzanie uslugami systemowymi, w tym uruchamianie, zatrzymywanie, restart i sprawdzanie statusu.

Obsluguje podglad logow uslugi, sprawdzanie stanu aktywnosci oraz wstrzymywanie i wznawianie uslug.


::: tip Nazwa uslugi moze zawierac przyrostek .service lub nie.
Uzyj podpolecenia log, aby wyswietlic wyjscie dziennika uslugi w czasie rzeczywistym.
:::


## Przykłady

Przyklad: uruchomienie uslugi nginx

```sh
x service start nginx
```

Przyklad: zatrzymanie uslugi nginx

```sh
x service stop nginx
```

Przyklad: restart uslugi nginx

```sh
x service restart nginx
```

Przyklad: sprawdzenie statusu uslugi nginx

```sh
x service status nginx
```

Przyklad: przegladanie logow uslugi nginx

```sh
x service log nginx
```

Przyklad: sprawdzenie, czy usluga nginx jest aktywna

```sh
x service isalive nginx
```

Przyklad: wstrzymanie uslugi nginx

```sh
x service pause nginx
```

Przyklad: wznowienie uslugi nginx

```sh
x service resume nginx
```

Przyklad: zarejestrowanie myservice w autostarcie

```sh
x service install myservice
```

Przyklad: usuniecie myservice z autostartu

```sh
x service uninstall myservice
```

## Użycie

```sh
x service [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa uslugi |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x service start](/pl/mod/service/start.md) | Uruchom wskazana usluge |
| [x service stop](/pl/mod/service/stop.md) | Zatrzymaj wskazana usluge |
| [x service restart](/pl/mod/service/restart.md) | Zrestartuj wskazana usluge |
| [x service status](/pl/mod/service/status.md) | Pokaz status uslugi |
| [x service log](/pl/mod/service/log.md) | Pokaz logi uslugi |
| [x service isalive](/pl/mod/service/isalive.md) | Sprawdz, czy usluga jest aktywna |
| [x service pause](/pl/mod/service/pause.md) | Wstrzymaj usluge |
| [x service resume](/pl/mod/service/resume.md) | Wznow wstrzymana usluge |
| [x service rm](/pl/mod/service/rm.md) | Usun usluge |
| [x service install](/pl/mod/service/install.md) | Zarejestruj usluge w autostarcie (generuje plist launchd lub jednostke systemd) |
| [x service uninstall](/pl/mod/service/uninstall.md) | Usun usluge z autostartu |
