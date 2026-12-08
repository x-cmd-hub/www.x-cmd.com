---
url: /pl/mod/clawhub.md
---
# x clawhub

ClawHub to marketplace umiejętności udostępniany przez zespół OpenClaw, oferujący starannie wyselekcjonowaną kolekcję pakietów umiejętności.

Moduł clawhub to lekki wrapper CLI x-cmd dla API platformy ClawHub, umożliwiający wyszukiwanie, przeglądanie, pobieranie, publikowanie i zarządzanie pakietami umiejętności.


::: tip Użytkownicy w Chinach domyślnie korzystają z przyspieszenia przez witrynę lustrzaną (cn.clawhub-mirror.com) obsługiwaną przez Huoshang Engine.
Lustro może doświadczać opóźnień synchronizacji — nowo opublikowane umiejętności mogą być tymczasowo niedostępne.

Aby wrócić do głównej witryny, uruchom `x clawhub --cfg endpoint="https://clawhub.ai"`.
:::

::: tip
Najpierw uruchom `x clawhub login`, aby móc korzystać z funkcji wymagających uwierzytelnienia, takich jak publikowanie
:::

::: tip
API ClawHub - https://clawhub.ai/api/v1/openapi.json
:::


## Przykłady

Przeglądaj najnowsze umiejętności

```sh
x clawhub explore
```

Zobacz top 10 popularnych umiejętności

```sh
x clawhub explore --sort trending --limit 10
```

Szukaj umiejętności zawierających http

```sh
x clawhub search "http"
```

Pokaż szczegóły umiejętności

```sh
x clawhub skill get ontology
```

Pobierz pakiet umiejętności do pliku

```sh
x clawhub download ontology -o ./ontology.zip
```

Zaloguj się tokenem

```sh
x clawhub login clh_xxxx
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x clawhub --cfg](/pl/mod/clawhub/--cfg.md) | Zarządzanie elementami konfiguracji (podgląd/ustawienie/usunięcie) |
| [x clawhub --cur](/pl/mod/clawhub/--cur.md) | Pokaż aktualnie obowiązujące wartości konfiguracji |
| [x clawhub login](/pl/mod/clawhub/login.md) | Zaloguj się na konto ClawHub |
| [x clawhub logout](/pl/mod/clawhub/logout.md) | Wyloguj się z konta ClawHub |
| [x clawhub whoami](/pl/mod/clawhub/whoami.md) | Pokaż informacje o aktualnie zalogowanym koncie |
| [x clawhub account](/pl/mod/clawhub/account.md) | Zarządzanie kontem (whoami/login/logout) |
| [x clawhub explore](/pl/mod/clawhub/explore.md) | Przeglądaj najnowsze umiejętności |
| [x clawhub search](/pl/mod/clawhub/search.md) | Przeszukaj marketplace umiejętności ClawHub |
| [x clawhub skill](/pl/mod/clawhub/skill.md) | Zarządzanie umiejętnościami (szukaj/pobierz/opublikuj/usuń/przenieś) |
| [x clawhub download](/pl/mod/clawhub/download.md) | Pobierz pakiet umiejętności |
| [x clawhub check](/pl/mod/clawhub/check.md) | Sprawdź lokalny katalog umiejętności pod kątem problemów przed publikacją |
| [x clawhub preview](/pl/mod/clawhub/preview.md) | Utwórz podgląd publikacji umiejętności w /tmp |
| [x clawhub publish](/pl/mod/clawhub/publish.md) | Pełny przepływ publikacji (check -&gt; preview -&gt; upload) |
