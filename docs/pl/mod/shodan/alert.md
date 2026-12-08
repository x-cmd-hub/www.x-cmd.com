---
url: /pl/mod/shodan/alert.md
---
# x shodan alert

Zarządzanie alarmami

## Przykłady

Interaktywny UI do wyświetlania szczegółów alertu sieciowego

```sh
x shodan alert ls
```

Tabela terminalowa do wyświetlania szczegółów alertu sieciowego

```sh
x shodan alert ll
```

Usuń alert na podstawie ID alertu

```sh
x shodan alert rm <alert ID>
```

Zmień adres IP powiązany z alertem na 1.1.1.1

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

Pobierz szczegóły alertu sieciowego

```sh
x shodan alert info <alert ID>
```

Utwórz alert Shodan o nazwie "google" dla hosta docelowego 8.8.8.8. Alert wygaśnie po 300 sekundach

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

Pokaż dostępne nazwy wyzwalaczy, reguły dopasowania i opisy

```sh
x shodan alert trigger ls
```

Wyświetlanie danych w tabeli terminalowej

```sh
x shodan alert trigger ll
```

Dodaj wskazany wyzwalacz do wskazanego &lt;Alert ID&gt;. Ten wyzwalacz będzie monitorował port 22 hosta docelowego 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Wywołaj alert, gdy wykryto &lt;trigger name&gt;

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

Usuń z białej listy; wznów otrzymywanie powiadomień dla wskazanego wyzwalacza

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | Interaktywny UI do wyświetlania szczegółów alertu sieciowego |
| [x shodan alert ll](#x-shodan-alert-ll) | Tabela terminalowa do wyświetlania szczegółów alertu sieciowego |
| [x shodan alert info](#x-shodan-alert-info) | Pobierz szczegóły alertu sieciowego |
| [x shodan alert create](#x-shodan-alert-create) | Utwórz alert do monitorowania zakresu sieci |
| [x shodan alert rm](#x-shodan-alert-rm) | Usuń alert |
| [x shodan alert edit](#x-shodan-alert-edit) | Edytuj sieci monitorowane w alercie |
| [x shodan alert trigger](#x-shodan-alert-trigger) | Zarządzanie wyzwalaczami |


### x shodan alert ls

Interaktywny UI do wyświetlania szczegółów alertu sieciowego


- **Użycie**:

```sh
x shodan alert ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetlanie surowych danych JSON |
| `--csv` | Wyświetlanie surowych danych CSV |
| `--app` | Wyświetlanie danych w interaktywnym UI |


### x shodan alert ll

Tabela terminalowa do wyświetlania szczegółów alertu sieciowego


- **Użycie**:

```sh
x shodan alert ll
```

### x shodan alert info

Pobierz szczegóły alertu sieciowego


- **Użycie**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetlanie surowych danych JSON |
| `--csv` | Wyświetlanie surowych danych CSV |
| `--app` | Wyświetlanie danych w tabeli terminalowej |


### x shodan alert create

Utwórz alert do monitorowania zakresu sieci


- **Użycie**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa alertu |
| `#2` | Adres IP |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--expire` | Liczba sekund, przez które alert powinien być aktywny |
| `--json` | Wyświetlanie surowych danych JSON |
| `--app` | Wyświetlanie danych w formacie YAML |


### x shodan alert rm

Usuń alert


- **Użycie**:

```sh
x shodan alert rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |


### x shodan alert edit

Edytuj sieci monitorowane w alercie


- **Użycie**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |
| `#2` | Adres IP |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetlanie surowych danych JSON |
| `--app` | Ignoruj określoną usługę, gdy pasuje do wyzwalacza. |


### x shodan alert trigger

Zarządzanie wyzwalaczami


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | Dodaj do białej listy; ignoruj określoną usługę, gdy pasuje do wyzwalacza. |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | Usuń z białej listy; wznów otrzymywanie powiadomień dla wskazanego wyzwalacza |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | Włącz wyzwalacz; odbieraj powiadomienia, gdy wskazany wyzwalacz zostanie spełniony |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | Wyłącz wyzwalacz; przestań odbierać powiadomienia dla wskazanego wyzwalacza |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | Pobierz listę dostępnych wyzwalaczy |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | Wyświetlanie danych w tabeli terminalowej |


### x shodan alert trigger add

Dodaj do białej listy; ignoruj określoną usługę, gdy pasuje do wyzwalacza.


- **Użycie**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |
| `#2` | Nazwa wyzwalacza |
| `#3` | Usługa podana w formacie "ip:port" (np. "1.1.1.1:80") |


### x shodan alert trigger rm

Usuń z białej listy; wznów otrzymywanie powiadomień dla wskazanego wyzwalacza


- **Użycie**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |
| `#2` | Nazwa wyzwalacza |


### x shodan alert trigger enable

Włącz wyzwalacz; odbieraj powiadomienia, gdy wskazany wyzwalacz zostanie spełniony


- **Użycie**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |
| `#2` | Nazwa wyzwalacza |


### x shodan alert trigger disable

Wyłącz wyzwalacz; przestań odbierać powiadomienia dla wskazanego wyzwalacza


- **Użycie**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator alertu |
| `#2` | Nazwa wyzwalacza |


### x shodan alert trigger ls

Pobierz listę dostępnych wyzwalaczy


- **Użycie**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetlanie surowych danych JSON |
| `--csv` | Wyświetlanie surowych danych CSV |
| `--app` | Wyświetlanie danych w interaktywnym UI |


### x shodan alert trigger ll

Wyświetlanie danych w tabeli terminalowej


- **Użycie**:

```sh
x shodan alert trigger ll
```