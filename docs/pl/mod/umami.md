---
url: /pl/mod/umami.md
---
# x umami

CLI umami


::: tip Uzyskanie tokenu dostępu Umami Cloud: https://umami.is/docs/cloud/api-key
- W środowisku interaktywnym użyj `x umami init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x umami --cfg token=<token>`, aby dodać token dostępu.
- Punkt końcowy API V2: https://api.umami.is (chmura) lub http://&lt;self-hosted&gt;/api (self-hosted v2)
:::


## Przykłady

Wypisz wszystkie witryny (domyślnie tabela interaktywna)

```sh
x umami site ls
```

Wypisz witryny w formacie CSV

```sh
x umami site ls --csv
```

Wypisz witryny w formacie TSV

```sh
x umami site ls --tsv
```

Wypisz witryny w formacie JSON

```sh
x umami site ls --json
```

Wypisz witryny w formacie YAML

```sh
x umami site ls --yml
```

Utwórz witrynę

```sh
x umami site create mysite example.com
```

Pobierz statystyki witryny

```sh
x umami site stat x-cmd
```

Pobierz statystyki witryny w JSON

```sh
x umami site stat x-cmd --json
```

Pobierz wyświetlenia stron

```sh
x umami site pv x-cmd
```

Pobierz wyświetlenia stron według dnia

```sh
x umami site pv x-cmd --unit day
```

Pobierz aktywnych użytkowników w tej chwili

```sh
x umami site active x-cmd
```

Pobierz statystyki adresów URL

```sh
x umami site metric x-cmd --type url
```

Pobierz rozkład według krajów

```sh
x umami site metric x-cmd --type country
```

Pobierz statystyki przeglądarek

```sh
x umami site metric x-cmd --type browser
```

Pobierz statystyki systemów operacyjnych

```sh
x umami site metric x-cmd --type os
```

Pobierz statystyki urządzeń

```sh
x umami site metric x-cmd --type device
```

Pobierz statystyki źródeł odesłań

```sh
x umami site metric x-cmd --type referrer
```

Pobierz zdarzenia witryny

```sh
x umami site event x-cmd
```

Resetuj witrynę (usuń wszystkie dane)

```sh
x umami site reset x-cmd
```

Pobierz dane zdarzeń

```sh
x umami event ls x-cmd
```

Pobierz statystyki pól zdarzeń

```sh
x umami event field x-cmd
```

Pobierz podsumowanie statystyk zdarzeń

```sh
x umami event stat x-cmd
```

Pobierz statystyki sesji

```sh
x umami session stat x-cmd
```

Pobierz informacje o bieżącym użytkowniku

```sh
x umami me ls --me
```

Pobierz zespoły użytkownika

```sh
x umami me ls --teams
```

Pobierz witryny użytkownika

```sh
x umami me ls --websites
```

Skonfiguruj token i punkt końcowy

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

Pokaż bieżącą konfigurację

```sh
x umami --cur
```

Konfiguracja interaktywna

```sh
x umami init
```

Utwórz witrynę w zespole

```sh
x umami site create mysite example.com --teamId <team-id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x umami cfg](/pl/mod/umami/cfg.md) | Zarządzanie konfiguracją modułu umami |
| [x umami cur](/pl/mod/umami/cur.md) | Konfiguracja modułu Umami do zarządzania bieżącą sesją |
| [x umami init](/pl/mod/umami/init.md) | Zainicjuj konfigurację za pomocą formularza interaktywnego |
| [x umami site](/pl/mod/umami/site.md) | Zarządzanie operacjami witryny i ich śledzenie |
| [x umami event](/pl/mod/umami/event.md) | Pobierz dane zdarzeń |
| [x umami me](/pl/mod/umami/me.md) | Pobierz informacje o bieżącym użytkowniku, zespołach i witrynach |
| [x umami session](/pl/mod/umami/session.md) | Operacje związane z sesją |
