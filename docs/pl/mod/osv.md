---
url: /pl/mod/osv.md
---
# x osv

Moduł `osv` to CLI projektu OSV (Open Source Vulnerabilities). Służy głównie do uzyskiwania informacji o podatnościach open source oraz do integracji narzędzi skanujących podatności, aby pomóc programistom i użytkownikom lepiej rozwiązywać problemy bezpieczeństwa oprogramowania.

OSV to projekt open source zainicjowany przez Google, którego celem jest udostępnienie ujednoliconej i snadno dostępnej bazy podatności oprogramowania open source. Jego oficjalna strona to https://osv.dev.

## Przykłady

Pobierz informacje o podatności na podstawie jej identyfikatora ( osv-*, cve-* itd., bez rozróżniania wielkości liter )

```sh
x osv osv-2020-111
```

Używa osv-scanner do skanowania pakietów zainstalowanych w systemie lub zależności lokalnych projektów i generowania jednolitego raportu SARIF

```sh
x osv sarif
```

Wygeneruj jednolity raport SARIF w formacie JSON, skanując zależności projektów pip w określonym katalogu

```sh
x osv sarif pip --json "<project dir>"
```

Zapytanie o podatnościach wskazanej wersji oprogramowania

```sh
x osv q -p jq -v 1.7.1
```

Zapytanie o podatnościach wskazanego oprogramowania

```sh
x osv q -p OSS-Fuzz,jq
```

Pobierz informacje o podatności OSV-2020-111 i wypisz je w formacie JSON.

```sh
x osv vuln --json OSV-2020-111
```

Szukaj w witrynie osv.dev podatności powiązanych z gitem.

```sh
x osv : git
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x osv ls](/pl/mod/osv/ls.md) | Wyświetl wszystkie Cloud Storage |
| [x osv q](/pl/mod/osv/q.md) | Zapytanie o podatnościach wskazanego pakietu i wersji |
| [x osv eco](/pl/mod/osv/eco.md) | Wyświetl ekosystemy obsługiwane przez OSV |
| [x osv scanner](/pl/mod/osv/scanner.md) | Skanowanie podatności za pomocą osv-scanner |
| [x osv sarif](/pl/mod/osv/sarif.md) | Używa osv-scanner do skanowania pakietów zainstalowanych w systemie lub zależności lokalnych projektów i generowania jednolitego raportu SARIF |
| [x osv vuln](/pl/mod/osv/vuln.md) | Pobierz informacje o podatności na podstawie jej identyfikatora |
| [x osv ddgo](/pl/mod/osv/ddgo.md) | Szukaj wskazanej treści w witrynie osv.dev |
| [x osv ddgoai](/pl/mod/osv/ddgoai.md) | Szukaj konkretnej treści w witrynie osv.dev i podsumuj ją za pomocą AI |
