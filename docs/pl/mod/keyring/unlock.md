---
url: /pl/mod/keyring/unlock.md
---
# x keyring unlock

Opcjonalne, rzeczywiste odblokowanie w macOS; inne systemy no-op + uwaga (zarządza demon)


::: tip
Tylko macOS: w pozostałych systemach pęki kluczy odblokowuje demon / sesja logowania; nie ma odblokowania z wiersza poleceń. W Linuksie secret_service / kwallet odblokowują się same przy logowaniu użytkownika; Windows Credential Manager — przy logowaniu do systemu. Aby wymusić ponowne odblokowanie, wyloguj się i zaloguj ponownie.
:::


## Przykłady

W macOS pyta o hasło; inne systemy no-op + uwaga

```sh
x keyring unlock
```

Skrypt macOS: przekaż hasło raz do odblokowania

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Użycie

```sh
x keyring unlock
```