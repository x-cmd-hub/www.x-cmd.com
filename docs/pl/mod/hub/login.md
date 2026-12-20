---
url: /pl/mod/hub/login.md
---
# x hub login

Logowanie / rejestracja konta


::: tip
Logowanie bez blokowania: wyświetlony URL wyślij użytkownikowi do autoryzacji. TOKEN i lokalna konfiguracja są już gotowe; po autoryzacji (do 60 s) API i podkomendy x hub działają od razu - do tego czasu ponawiaj przy 401 token_not_active.
:::


## Przykłady

Logowanie/rejestracja konta (ujednolicona autoryzacja), agenci AI mogą uruchomić to bezpośrednio

```sh
x hub login
```

Otwórz przeglądarkę, aby autoryzować logowanie (GitHub/WeChat/e-mail dostępne w przeglądarce)

```sh
x hub login website
```

Logowanie kodem QR WeChat bezpośrednio w terminalu (uwierzytelnienie właściciela, bez strony zgody)

```sh
x hub login wxqr
```

Bezpośrednie logowanie przez weryfikację e-mail (uwierzytelnienie właściciela, bez strony zgody)

```sh
x hub login email <email>
```

Logowanie bez blokowania: wypisuje URL i TOKEN, zapisuje konfigurację i natychmiast wraca

```sh
x hub login agent
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | Otwórz przeglądarkę, aby się zalogować i autoryzować |
| [x hub login wxqr](#x-hub-login-wxqr) | Kod QR WeChat w terminalu, zeskanuj, aby się zalogować |
| [x hub login email](#x-hub-login-email) | Logowanie przez weryfikację e-mail (wymaga powiązanego e-maila) |
| [x hub login agent](#x-hub-login-agent) | Bez blokowania: wypisuje URL i TOKEN, a następnie kończy z zapisaną konfiguracją; postępuj zgodnie z wypisanym HINT |


### x hub login website

Otwórz przeglądarkę, aby się zalogować i autoryzować


- **Użycie**:

```sh
x hub login website
```

### x hub login wxqr

Kod QR WeChat w terminalu, zeskanuj, aby się zalogować


- **Użycie**:

```sh
x hub login wxqr
```

### x hub login email

Logowanie przez weryfikację e-mail (wymaga powiązanego e-maila)


- **Użycie**:

```sh
x hub login email
```

### x hub login agent

Bez blokowania: wypisuje URL i TOKEN, a następnie kończy z zapisaną konfiguracją; postępuj zgodnie z wypisanym HINT


- **Użycie**:

```sh
x hub login agent
```