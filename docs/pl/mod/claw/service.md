---
url: /pl/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

Zarządzaj usługą tła x claw


::: tip Operacje usługi można również wywoływać bezpośrednio przez x claw start/stop/restart/status/log.
Użyj install/uninstall, aby zarejestrować lub usunąć wpisy usługi uruchamianej przy starcie.
:::


## Przykłady

Przykład: uruchom usługę tła claw

```sh
x claw service start
```

Przykład: zarejestruj claw jako usługę uruchamianą przy starcie

```sh
x claw service install
```

Przykład: usuń claw z usług uruchamianych przy starcie

```sh
x claw service uninstall
```

Przykład: sprawdź stan usługi claw

```sh
x claw service status
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | Uruchom usługę tła x claw |
| [x claw service stop](#x-claw-service-stop) | Zatrzymaj usługę tła x claw |
| [x claw service restart](#x-claw-service-restart) | Uruchom ponownie usługę tła x claw |
| [x claw service status](#x-claw-service-status) | Pokaż stan usługi x claw |
| [x claw service log](#x-claw-service-log) | Pokaż dzienniki usługi x claw |
| [x claw service install](#x-claw-service-install) | Zarejestruj x claw jako usługę uruchamianą przy starcie |
| [x claw service uninstall](#x-claw-service-uninstall) | Usuń x claw z usług uruchamianych przy starcie |


### x claw service start

Uruchom usługę tła x claw



::: tip Uruchamia tylko demon x-claw-service; żadna platforma komunikacyjna nie jest łączona automatycznie.
Po uruchomieniu połącz platformę poleceniem `x claw connect <im>`, np.:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Jeśli istnieją aktywne czaty, heartbeat usługi utrzyma je połączone.



    W przeciwnym razie zalogowana zostanie zalecana gotowa platforma.
:::


- **Przykłady**:

Scenariusz: Uruchom usługę claw w tle

```sh
x claw start
```

Scenariusz: Ręcznie połączyć WeChat po uruchomieniu usługi

```sh
x claw connect weixin
```

Scenariusz: Ręcznie połączyć wszystkie grupy Feishu po uruchomieniu usługi

```sh
x claw connect feishu:groups
```

- **Użycie**:

```sh
x claw service start
```

### x claw service stop

Zatrzymaj usługę tła x claw



::: tip
Zatrzymaj usługę w tle X-Claw i proces heartbeat. Aby odłączyć platformy IM, użyj `x claw disconnect`.
:::


- **Przykłady**:

Scenariusz: Całkowicie zatrzymać usługę claw w tle i proces heartbeat

```sh
x claw stop
```

- **Użycie**:

```sh
x claw service stop
```

### x claw service restart

Uruchom ponownie usługę tła x claw



::: tip Uruchom ponownie demon x-claw-service i przywróć wszystkie aktywne połączenia IM.
Jeśli nie ma aktywnej czatu IM, żadna platforma nie zostanie połączona automatycznie.

Do zarządzania połączeniami użyj `x claw connect <im>` / `x claw disconnect <im>`.
:::


- **Przykłady**:

Scenariusz: uruchom ponownie usługę i przywróć aktywne połączenia IM

```sh
x claw restart
```

Scenariusz: uruchom ponownie bramę po zmianach konfiguracji

```sh
x claw restart
```

- **Użycie**:

```sh
x claw service restart
```

### x claw service status

Pokaż stan usługi x claw



::: tip Domyślnie używa przyjaznego blokowego formatu z Overview / Heartbeat / IM Connections / Cron Jobs.
Dla wyjścia czytelnego maszynowo użyj `x claw status --yaml`.
:::


- **Przykłady**:

Scenariusz: Szybko sprawdzić, czy brama działa, i przejrzeć połączenia IM oraz stan Agentów

```sh
x claw status
```

Scenariusz: Wygeneruj YAML do parsowania przez skrypt

```sh
x claw status --yaml
```

- **Użycie**:

```sh
x claw service status [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yaml` | Wypisz YAML czytelny maszynowo (tak samo jak wcześniejsze zachowanie x claw status) |


### x claw service log

Pokaż dzienniki usługi x claw



::: tip Logi zawierają przetwarzanie wiadomości i zapisy heartbeat dla wszystkich platform IM.
Domyślnie pokazywane jest ostatnie 50 wpisów logu, a następnie śledzona jest aktywna wyjście.

Obsługiwane są wielowierszowe wpisy (np. wyjście Agenta).

Logi debugowania `D|claw:` są domyślnie ukryte; użyj --debug, aby je pokazać.

Logi heartbeat są poprzedzone prefiksem [HB] dla łatwej identyfikacji.
:::


- **Przykłady**:

Scenariusz: wyświetl ostatnie 50 wpisów logu w czasie rzeczywistym, aby zdiagnozować niedawne problemy z przetwarzaniem wiadomości lub heartbeat

```sh
x claw log
```

Scenariusz: wyświetl logi z ostatnich 30 minut

```sh
x claw log --since 30m
```

Scenariusz: wyświetl ostatnie 100 wpisów logu

```sh
x claw log --last 100
```

Scenariusz: wyświetl pełną historię logów

```sh
x claw log --all
```

Scenariusz: wyświetl pełne logi, w tym informacje debugowania claw

```sh
x claw log --debug
```

- **Użycie**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--since` |  | Pokaż logi od podanego czasu |
| `--last` |  | Pokaż tylko ostatnie N wpisów logu najwyższego poziomu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all` | Wyświetl pełną historię (domyślnie pokazuje ostatnie 50 wpisów) |
| `--debug` | Pokaż logi debugowania modułu claw (domyślnie ukryte) |


### x claw service install

Zarejestruj x claw jako usługę uruchamianą przy starcie



::: tip Jeśli usługa nie jest uruchomiona, zostanie uruchomiona przed rejestracją.
Po rejestracji claw uruchomi się automatycznie przy starcie systemu.
:::


- **Przykłady**:

Przykład: zarejestruj claw jako usługę uruchamianą przy starcie

```sh
x claw service install
```

Przykład: włącz automatyczne uruchamianie po wdrożeniu

```sh
x claw service install
```

- **Użycie**:

```sh
x claw service install
```

### x claw service uninstall

Usuń x claw z usług uruchamianych przy starcie



::: tip
Usługa nie będzie już automatycznie uruchamiana przy starcie, ale działająca usługa nie zostanie zatrzymana.
:::


- **Przykłady**:

Przykład: usuń claw z usług uruchamianych przy starcie

```sh
x claw service uninstall
```

Przykład: wyczyść wpisy uruchamiania przy starcie przed odinstalowaniem

```sh
x claw service uninstall
```

- **Użycie**:

```sh
x claw service uninstall
```