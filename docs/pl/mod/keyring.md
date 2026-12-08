---
url: /pl/mod/keyring.md
---
# x keyring

Lokalna notatka s szyfrowaniem na poziomie systemu: przechowuj klucze / dane logowania / krytyczne informacje (tokeny API / klucze prywatne SSH / hasła do baz / certyfikaty TLS / konta usługowe / wszelkie dane wrażliwe, których nie chcesz przechowywać w postaci jawnej) w natywnym zaszyfrowanym magazynie poświadczeń systemu (macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager), chronionym przez bezpieczeństwo systemu, z szyfrowaniem w spoczynku na dysku lokalnym. Dostępne między powłokami i sesjami bez plików .env i bez historii poleceń. Przestrzeń nazw domyślnie to x-cmd-&lt;UID&gt;. Do uwierzytelniania przy każdym dostępie / zatwierdzania sieciowego / synchronizacji między urządzeniami użyj op/bw/vault.


::: tip
Zakres użycia: lokalnie + szyfrowanie na poziomie systemu + szyfrowanie w spoczynku = mała zaszyfrowana notatka. Pasuje do: wszystkiego, czego nie chcesz przechowywać jawnie — tokenów API / kluczy prywatnych SSH / haseł do baz / kodów odzyskiwania / certyfikatów klienta TLS / kont usługowych. Nie pasuje do: uwierzytelniania przy każdym dostępie / zatwierdzania sieciowego (`op/bw/vault`) / synchronizacji między urządzeniami (iCloud Keychain przez `cget/cset/cls` lub inne narzędzie).
:::

::: tip
Przestrzeń nazw wg UID: domyślnie `--ns` to x-cmd-&lt;UID&gt;. Skrypty o tym samym UID nadpisują się nawzajem (wygrywa ostatni zapis). Aby mieć niezależne sloty, nadaj każdemu własny `--ns` (np. `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
Wejście dla `set`: zalecane `printf '%s' "$pw" | x keyring set ...` (nie używaj `echo`, dodaje końcowy znak nowej linii) lub cichy monit w tty. Puste hasło jest odrzucane.
:::

::: tip
Skrypty o tym samym UID mogą zrzucić wszystkie Twoje wpisy: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. x keyring nie blokuje tej warstwy — model systemu jest taki sam na wszystkich trzech. Nie trzymaj krytycznych wpisów w pęku kluczy systemu; do naprawdę wrażliwych użyj op/bw/vault.
:::

::: tip
`lock` / `unlock` naprawdę blokuje tylko w macOS; pozostałe systemy obsługują demon / sesja logowania, nie ma interfejsu CLI. **Głównym przepływem jest szyfrowanie w spoczynku; lock/unlock jest opcjonalne.**
:::


## Przykłady

Zapisz: zapisz token / klucz prywatny / informację krytyczną do wpisu (github, alice) w pęku kluczy

```sh
x keyring set github alice
```

Pobierz: $(x keyring get github alice) wewnątrz skryptu bezpośrednio odczytuje sekret

```sh
x keyring get github alice
```

Skryptowo: przekazuj hasło przez stdin, aby nie zostawiać jawnego tekstu w historii poleceń

```sh
printf '%s' "$pw" | x keyring set github alice
```

Audyt: wypisz, które wpisy zapisałem

```sh
x keyring ls
```

Opcjonalne: rzeczywiste zablokowanie pęku kluczy w macOS; Linux / Windows zarządza demon, no-op + uwaga

```sh
x keyring lock
```

iCloud Keychain (macOS): tak samo jak `set`, ale synchronizowane z urządzeniami Apple

```sh
x keyring cset github alice
```

Zmiana backendu: w Linuxie SecretService / KWallet, w macOS Keychain

```sh
x keyring backend set secret_service
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x keyring get](/pl/mod/keyring/get.md) | Pobierz z pęku kluczy już zapisane hasło |
| [x keyring get_](/pl/mod/keyring/get_.md) | get przyjazny skryptom — zapisuje do zmiennej; do dokładnego round-tripu w skryptach |
| [x keyring set](/pl/mod/keyring/set.md) | Zapisz hasło do pęku kluczy; przestrzeń nazw domyślnie to x-cmd-&lt;UID&gt;. Przekaż hasło przez stdin (lub przez cichy monit w tty) |
| [x keyring ls](/pl/mod/keyring/ls.md) | Wypisz wpisy (domyślnie tylko własny UID); wynik to service&lt;TAB&gt;namespace |
| [x keyring rm](/pl/mod/keyring/rm.md) | Usuń wpis |
| [x keyring lock](/pl/mod/keyring/lock.md) | Opcjonalne, rzeczywiste zablokowanie w macOS; inne systemy no-op + uwaga |
| [x keyring unlock](/pl/mod/keyring/unlock.md) | Opcjonalne, rzeczywiste odblokowanie w macOS; inne systemy no-op + uwaga (zarządza demon) |
| [x keyring cget](/pl/mod/keyring/cget.md) | Odczyt z iCloud Keychain (tylko macOS; `c` = cloud) — omija pęku kluczy logowania i synchronizuje się między urządzeniami Apple |
| [x keyring cget_](/pl/mod/keyring/cget_.md) | cget przyjazny skryptom — odczyt z iCloud Keychain do zmiennej; do dokładnego round-tripu w skryptach |
| [x keyring cset](/pl/mod/keyring/cset.md) | Zapis do iCloud Keychain (tylko macOS) — synchronizuje się z urządzeniami Apple |
| [x keyring cls](/pl/mod/keyring/cls.md) | Wypisanie iCloud Keychain (tylko macOS) |
| [x keyring crm](/pl/mod/keyring/crm.md) | Usunięcie z iCloud Keychain (tylko macOS) |
| [x keyring backend](/pl/mod/keyring/backend.md) | Przełącz lub odczytaj backend systemu (keychain / secret_service / kwallet / windows / null) |
