---
url: /pl/mod/hub/cookbook-4.md
---

# x-cmd hub

Wyślij cokolwiek i w kilka sekund otrzymaj bezpośredni link. Działa przez Web, CLI i API, a jednym kliknięciem można wdrożyć je na własne konto Cloudflare.

## Wypełnianie brakującego ogniwa w przepływie pracy dewelopera

> **Między „trwałym archiwum” Gita a „masową pamięcią masową” S3 leży pominięta luka.**
>
> Kod źródłowy i obrazy kontenerów są trzymane w idealnym porządku, podczas gdy treści „ulotne” — artefakty budowania, raporty testów, jednorazowe paczki demonstracyjne — zostają bezdomne.
>
> Obecny stan to same kompromisy: konfigurowanie polityk IAM w S3 tylko po to, by udostępnić log o 10 KB, to **przerost formy nad treścią**; commitowanie wyników budowania do Gita to **katastrofa operacyjna**; a poleganie na osobistych dyskach chmurowych lub narzędziach komunikacji to **ślepy zaułek dla automatyzacji**.
>
> **x-cmd hub wypełnia tę brakującą część.** To natychmiastowa przestrzeń dystrybucji zaprojektowana dla deweloperów, łącząca niezawodność magazynu chmurowego z szybkością lokalnego CLI.

## Cztery kluczowe scenariusze: od „wystarczy" do „profesjonalnie"

::::ul
:::li 01. Dostarczanie: bądź profesjonalny, pomijając „tarcie przy pobieraniu"
**Problem:** Wysyłanie paczki do klienta. Załączniki e-mail są za duże, a linki z dysków chmurowych trzecich stron witają odbiorcę ścianą reklam, banerami cookies, a nawet wymuszonym logowaniem.

**Rozwiązanie:** `x hub put app.zip --public`. To, co dostajesz klient, to czysty bezpośredni link **na Twojej własnej domenie** — bez zbędnych opakowań, pobieranie jednym kliknięciem. Obsługiwane są także ochrona hasłem i automatyczne wygasanie, dzięki czemu proces dostarczania pozostaje naprawdę profesjonalny.
:::

:::li 02. Prezentacje: pokaż, nie tylko wysyłaj
**Problem:** Wysłanie archiwum ZIP oznacza, że odbiorca musi przejść przez „pobierz → rozpakuj → znajdź plik wejściowy → obejrzyj lokalnie". Każdy dodatkowy krok kosztuje 20% wartości, którą chcesz przekazać.

**Rozwiązanie:** Wgraj ZIP, a natychmiast stanie się on działającą statyczną stroną. x-cmd hub automatycznie go rozpakowuje i wykrywa `index.html`. Jedno kliknięcie w link, a odbiorca widzi działającą stronę — najszybsza droga od prototypu do prezentacji.
:::

:::li 03. Współpraca: niech Markdown naprawdę służy do „czytania"
**Problem:** Wysyłanie plików `.md` mailem albo przez Slack oznacza, że odbiorca albo widzi surową zupę znaczników, albo musi pobrać plik i otworzyć go w dedykowanym edytorze.

**Rozwiązanie:** Wgraj notatkę, a natychmiast wyrenderuje się ona jako dopracowana strona tylko do odczytu, z diagramami Mermaid i przepisaniem linków względnych. Dzielisz się **przeglądalnym, interaktywnym lekkim dokumentem**, a nie bryłą surowego tekstu.
:::

:::li 04. Monitoring: spraw, by wyjście automatyzacji stało się „obserwowalne"
**Problem:** Raporty testów i wyniki pokrycia HTML z przebiegów CI/CD zwykle leżą na maszynie budującej. Nawet krótki rzut oka oznacza wygadywanie, jak je stamtąd wydobyć.

**Rozwiązanie:** Dodaj na końcu skryptu jedno `x hub put`. Raporty wgrywają się automatycznie z trwałym linkiem, a konsola internetowa pokazuje w czasie rzeczywistym rejestry dostępu — czy ktoś w ogóle zajrzał i ile razy — co zamyka pętlę informacji zwrotnej.
:::
::::

## Dwa silniki: wydajność i kontrola

::::ul
:::li 💻 Perspektywa terminala (wydajność)
`x-cmd hub` jest głęboko zintegrowany z zestawem narzędzi `x-cmd`, dając szybkie doświadczenie pracy:

```bash
# Zdobądź link do udostępnienia w kilka sekund
$ x hub share --file <file_path>

# Wgraj plik z klienta
$ x hub put <file_path>

# Odczytaj zdalny plik tekstowy wprost, bez pobierania
$ x hub cat path/to/log.txt
```
:::

:::li 🌐 Perspektywa sieci (płaszczyna kontroli)
Intuicyjna konsola graficzna daje globalny obraz Twoich zasobów chmurowych:

- **Pulpit zasobów**: zarządzaj każdym wgranym plikiem na jednym ekranie, zamiast przekopywać historię terminala w poszukiwaniu adresów URL
- **Podgląd treści**: oglądaj wyrenderowany Markdown w sieci
- **Statystyki ruchu**: podgląd w czasie rzeczywistym kliknięć i zużycia przepustowości dla każdego linku
:::
::::

## Plan rozwoju: w kierunku repozytorium napędzanego przez AI

Nie chodzi tylko o przechowywanie — plan zakłada wstrzyknięcie AI w każdy bajt przepływu pracy dewelopera:

- [ ] **Wyszukiwanie semantyczne AI**: zapytaj po ludzku — „znajdź raport testów z zeszłego tygodnia dla modułu płatności" — a AI znajdzie treść
- [ ] **Edycja online AI**: dopracuj, streść lub przetłumacz Markdown i kod bezpośrednio w interfejsie internetowym
- [ ] **Silnik podświetlania kodu**: natywny podgląd wszystkich głównych języków programowania, nie tylko Markdown

## Twoje dane zostają w Twojej infrastrukturze

Zbudowane na Cloudflare Workers + R2 + D1. Wdroż prosto na własne konto CF i używaj własnej domeny. **Zero kosztów operacyjnych serwera, pełna kontrola nad Twoimi danymi.**

[Zacznij](https://hub.x-cmd.com) | [Zobacz na GitHubie](https://github.com/x-cmd-hub/x-hub)
