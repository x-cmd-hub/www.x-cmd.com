---
url: /pl/mod/hub/cookbook-3.md
---

# Hostowanie samodzielne x hub

hub to usługa synchronizacji w chmurze i udostępniania należąca do [x-cmd](https://x-cmd.com). x-cmd dostarcza **pakiet do hostowania samodzielnego**: wdroż backendu i frontendu x-hub na własne konto Cloudflare, z danymi pozostającymi w Twoim własnym koncie CF (D1 / R2 / KV).

::: info Zalety hostowania samodzielnego
- **Darmowy plan wystarczy**: darmowy plan Cloudflare plus darmowy limit R2 (10 GB przestrzeni) pokrywają codzienne potrzeby osób prywatnych i małych zespołów
- **Twoje dane zostają na Twoim koncie**: każdy zasób powstaje na Twoim własnym koncie CF, w każdej chwili widocznym i możliwym do zarządzania w panelu
:::

## 1. Wymagania wstępne

::::ol
:::li Konto Cloudflare
Darmowy plan wystarczy. Jeśli go nie masz, załóż konto Cloudflare na [dash.cloudflare.com](https://dash.cloudflare.com).
:::

:::li Aktywuj magazyn R2 (jednorazowo, około minuty)
hub trzyma swoje pliki w R2, więc nowe konto musi je raz aktywować — potem nie musisz o tym myśleć:

1. Zaloguj się na [dash.cloudflare.com](https://dash.cloudflare.com) i w lewym pasku bocznym otwórz **Storage & Databases → R2 Object Storage**
2. Podążaj za podpowiedziami, aby aktywować. — **Darmowy limit obejmuje 10 GB przestrzeni + 1 milion operacji klasy A miesięcznie, co w zupełności wystarczy do użytku osobistego**
:::
::::

## 2. Szybki start

```bash
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```

::: tip Chcesz najpierw przejrzeć skrypt albo masz problem z pobieraniem?
Pobierz pakiet dla swojej platformy (`vX.Y.Z_<os>_<arch>.tar.gz`) ze strony [Releases](https://github.com/x-cmd-hub/x-hub/releases), rozpakuj go i uruchom `bash deploy.sh` — reszta przebiegu jest identyczna.
:::

## 3. Weryfikacja po wdrożeniu

```bash
# Sprawdzenie zdrowia backendu (adres URL jest wypisywany po zakończeniu wdrożenia)
curl https://<worker-url>/ping
# powinno zwrócić {"ping":"pong"}

# Frontend: otwórz w przeglądarce adres Pages wypisany na końcu wdrożenia
```

Jeśli oba sprawdzenia przejdą, wdrożenie jest zakończone — kolejne sekcje możesz czytać zależnie od potrzeb.

## Nie możesz otworzyć przeglądarki, żeby się zalogować? (Kontenery / Serwery)

Zwykłe wdrożenie otwiera przeglądarkę, aby zalogować się do Cloudflare i autoryzować; kontenery / maszyny wirtualne / serwery nie mają przeglądarki, więc przełącz się na **token API**.

::::ol
:::li Otwórz stronę zarządzania tokenami
Zaloguj się na [dash.cloudflare.com](https://dash.cloudflare.com) → lewy pasek boczny **Manage Account → Account API Tokens** → **Create Token** w prawym górnym rogu.
:::

:::li Utwórz token niestandardowy
Pomiń listę szablonów na górze, przewiń w dół do **Create Custom Token → Get started** i nadaj tokenowi nazwę (np. `x-hub-deploy`).
:::

:::li Ustaw uprawnienia
Szybki sposób: wybierz **Read/Write all resources** (pełny odczyt i zapis). Token jest tymczasowy — usuń go po zakończeniu wdrożenia (patrz uwaga poniżej).
:::

:::li Wygeneruj i użyj tokenu
Po utworzeniu tokenu skopiuj token API (jest pokazywany tylko raz). Następnie w kontenerze / maszynie wirtualnej:

```bash
export CLOUDFLARE_API_TOKEN=<your-token>
curl -fsSL https://raw.githubusercontent.com/x-cmd-hub/x-hub/main/deploy.sh | bash
```
:::
::::

:::details Zaawansowane: uprawnienia zgodne z zasadą minimalnych praw
Wolisz nie przyznawać pełnego dostępu? W sekcji Permissions dodaj każdy wiersz z tej tabeli (ostatni jest potrzebny tylko przy własnej domenie):

| # | Zakres | Zasób | Akcja |
|---|-------|----------|--------|
| 1 | Konto | Workers Scripts | Edycja |
| 2 | Konto | Workers KV Storage | Edycja |
| 3 | Konto | Workers R2 Storage | Edycja |
| 4 | Konto | D1 | Edycja |
| 5 | Konto | Pages | Edycja |
| 6 (opcjonalnie) | Strefa | Workers Routes | Edycja |

Brak któregokolwiek wiersza powoduje błąd uprawnień w odpowiednim kroku (brak D1 oznacza na przykład brak bazy danych).
:::

::: warning
Wycieknięty token to wyciek uprawnień do konta. Po zakończeniu pracy unieważnij go lub usuń ze strony zarządzania tokenami.
:::

## 4. Własna konfiguracja

Przed wdrożeniem edytuj `deploy.conf` wewnątrz pakietu (a potem uruchom ponownie `bash deploy.sh`, aby zastosować zmiany):

| Opcja | Domyślnie | Opis |
|--------|---------|-------------|
| `WORKER_NAME` | `hub` | Nazwa usługi backendowego Workera (małe litery/cyfry/myślniki) |
| `SHARE_DOMAIN` | pusty | Domena główna hostowana w Cloudflare; puste = pytanie podczas wdrożenia |
| `PAGES_PROJECT` | pusty | Nazwa projektu Pages dla frontendu; puste = pytanie podczas wdrożenia (domyślnie `x-hub-web`) |
| `TRAFFIC_LIMIT_BYTES` | `1073741824` | Miesięczny limit ruchu na użytkownika (1 GB) |
| `R2_BUCKET` | `x-hub-files` | Nazwa wiadra R2 (istniejące wiadro o tej samej nazwie jest wykorzystywane) |
| `D1_NAME` | `x-hub-db` | Nazwa bazy danych D1 (istniejąca baza o tej samej nazwie jest wykorzystywana) |

### O domenie (SHARE_DOMAIN)

**Dlaczego konfigurować domenę**: jedyną funkcją, na którą ma wpływ, jest **udostępnianie przez subdomeny** — po skonfigurowaniu każdy użytkownik dostaje własną stronę udostępniania pod `username.twoja-domena` (np. `alice.example.com`). Wymaga to powiązania trasy wieloznacznej `*.domena` z Workerem, co działa tylko z domeną hostowaną w Cloudflare; `workers.dev` tego nie obsługuje. Własna domena daje też czystsze adresy (`api.domena` / `hub.domena`) i zdejmuje zależność od domen publicznych takich jak `workers.dev` / `pages.dev` (które są blokowane w niektórych sieciach).

**Bez domeny**: wszystko działa. Backend działa pod `<worker>.workers.dev`, a frontend pod `<project>.pages.dev`; synchronizacja, pliki, udostępnianie ścieżek przez `/s/:id` i wszystkie pozostałe funkcje podstawowe działają bez problemów — niedostępne jest tylko udostępnianie przez subdomeny. Jeśli kupisz domenę później, umieść ją w Cloudflare, ustaw `SHARE_DOMAIN` i uruchom ponownie `bash deploy.sh`, aby ją włączyć.

**Z domeną**: najpierw umieść domenę w Cloudflare (panel → Add a Site i podążaj za podpowiedziami, aby wskazać serwerom nazw rejestratora adresy przydzielone przez CF), a potem ustaw `SHARE_DOMAIN` na domenę główną — skrypt wdrożeniowy automatycznie skonfiguruje trasę wieloznaczną i adresy subdomen.

## 5. Aktualizacja

Pobierz nowy pakiet ze strony [Releases](https://github.com/x-cmd-hub/x-hub/releases), rozpakuj go i uruchom wdrożenie ponownie w nowym katalogu:

```bash
tar -xzf vX.Y.Z_<os>_<arch>.tar.gz
cd vX.Y.Z_<os>_<arch>
bash deploy.sh    # gdy zostanie wykryty istniejący Worker, wybierz "update code" — wszystkie dane zostają zachowane
```

To w porządku, jeśli nowy katalog nie zawiera starej konfiguracji: skrypt automatycznie znajdzie istniejące wdrożenie na Twoim koncie i wykorzysta wszystkie zasoby.

## 6. Najczęściej zadawane pytania

:::details Błędy CORS w interfejsie {open}
Sprawdź, czy `ALLOWED_ORIGINS` w pliku `wrangler.toml` w katalogu wdrożenia zawiera domenę frontendu; dodaj ją, jeśli jej brakuje, i uruchom ponownie `bash deploy.sh`.
:::

:::details Link weryfikacyjny e-maila zwraca 404 {open}
Uruchom `grep FRONT_END_URL wrangler.toml`; wartością powinno być `https://<pages-project>.pages.dev` (adres frontendu, nie API). Popraw ją, jeśli jest błędna, i uruchom ponownie `bash deploy.sh`.
:::

:::details Błąd R2 10042 / włącz R2 {open}
R2 nie jest jeszcze aktywowane na Twoim koncie CF: panel → R2 Object Storage → aktywuj, a potem uruchom ponownie skrypt wdrożeniowy.
:::

## Wsparcie i opinie

- Zgłaszaj problemy: [Issues](https://github.com/x-cmd-hub/x-hub/issues)
- Więcej dokumentacji w `deploy/docs/` i `docs/` wewnątrz pakietu wdrożeniowego
