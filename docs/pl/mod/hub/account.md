---
url: /pl/mod/hub/account.md
---
# x hub account

Zarządzanie kontem — przegląd informacji, zmiana nazwy, powiązanie, upgrade planu

## Przykłady

Pokaż informacje o koncie (nazwa, region, e-mail, plan, zużycie pamięci)

```sh
x hub account info
```

Zaloguj się / zarejestruj konto

```sh
x hub account login
```

Zaloguj się e-mailem

```sh
x hub account login email <email>
```

Zmień nazwę konta

```sh
x hub account rename <new_name>
```

Przypisz e-mail

```sh
x hub account bind email <email>
```

Zmień plan konta na wyższy

```sh
x hub account upgrade --plan <plan>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Zaloguj się / zarejestruj konto, automatyczna rejestracja, jeśli nie istnieje |
| [x hub account logout](#x-hub-account-logout) | Wyloguj się, usuń lokalny token i klucze |
| [x hub account info](#x-hub-account-info) | Pokaż informacje o koncie (nazwa, region, e-mail, plan) i zużycie pamięci w chmurze |
| [x hub account rename](#x-hub-account-rename) | Zmień nazwę konta |
| [x hub account upgrade](#x-hub-account-upgrade) | Zmień plan konta na wyższy (starter / pro, miesięcznie lub rocznie) |
| [x hub account bind](#x-hub-account-bind) | Przypisz e-mail, po przypisaniu umożliwia logowanie e-mailem |
| [x hub account delete](#x-hub-account-delete) | Usuń konto (nieodwracalne) |


### x hub account login

Zaloguj się / zarejestruj konto, automatyczna rejestracja, jeśli nie istnieje



::: tip Przebieg logowania dla agentów AI:
1. Uruchom `x hub login`
2. Odczytaj URL=xxx z wyjścia
3. Wyślij URL użytkownikowi i poproś go o otwarcie go w przeglądarce oraz o ukończenie autoryzacji (użytkownik nie musi potwierdzać, program odpytuje automatycznie)
4. Poczekaj, aż w wyjściu pojawi się STATUS=success, co oznacza udane logowanie

Jeśli odpytywanie upłynie czasowo lub zostanie przerwane (STATUS=timeout), po tym jak użytkownik

zakończy autoryzację, uruchom `x hub login verify`, aby sprawdzić ponownie:

STATUS=success oznacza udane logowanie, STATUS=pending oznacza, że autoryzacja

w przeglądarce nie została jeszcze zakończona.
:::


- **Przykłady**:

Logowanie/rejestracja konta, agenci AI mogą uruchomić to bezpośrednio

```sh
x hub login
```

Zaloguj się przez GitHub

```sh
x hub login github
```

Zaloguj się e-mailem

```sh
x hub login email <email>
```

Zaloguj się przez WeChat, ustaw wygaśnięcie (np. 1d, 7d)

```sh
x hub login --expire <duration> wechat
```

Logowanie e-mailem z własnym czasem ważności i regionem

```sh
x hub login --expire <duration> --region <region> email <email>
```

Ręcznie sprawdzić, czy logowanie się zakończyło (ponowna kontrola po zakończeniu automatycznego odpytywania)

```sh
x hub login verify
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | Logowanie kodem QR WeChat |
| [x hub account login wechat](#x-hub-account-login-wechat) | Logowanie do WeChat przez stronę internetową |
| [x hub account login github](#x-hub-account-login-github) | Logowanie do GitHub przez stronę internetową |
| [x hub account login email](#x-hub-account-login-email) | Logowanie e-mailem (wymaga wcześniejszego powiązania adresu e-mail) |
| [x hub account login verify](#x-hub-account-login-verify) | Ręcznie sprawdzić, czy logowanie się zakończyło (użyj po zakończeniu automatycznego odpytywania) |


### x hub account login wxqr

Logowanie kodem QR WeChat


- **Użycie**:

```sh
x hub account login wxqr
```

### x hub account login wechat

Logowanie do WeChat przez stronę internetową


- **Użycie**:

```sh
x hub account login wechat
```

### x hub account login github

Logowanie do GitHub przez stronę internetową


- **Użycie**:

```sh
x hub account login github
```

### x hub account login email

Logowanie e-mailem (wymaga wcześniejszego powiązania adresu e-mail)


- **Użycie**:

```sh
x hub account login email
```

### x hub account login verify

Ręcznie sprawdzić, czy logowanie się zakończyło (użyj po zakończeniu automatycznego odpytywania)


- **Użycie**:

```sh
x hub account login verify <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Token logowania (opcjonalnie, domyślnie token z ostatniego odpytywania) |


### x hub account logout

Wyloguj się, usuń lokalny token i klucze


- **Użycie**:

```sh
x hub account logout
```

### x hub account info

Pokaż informacje o koncie (nazwa, region, e-mail, plan) i zużycie pamięci w chmurze


- **Użycie**:

```sh
x hub account info
```

### x hub account rename

Zmień nazwę konta


- **Użycie**:

```sh
x hub account rename <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nowa nazwa konta [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Zmień plan konta na wyższy (starter / pro, miesięcznie lub rocznie)


- **Użycie**:

```sh
x hub account upgrade
```

### x hub account bind

Przypisz e-mail, po przypisaniu umożliwia logowanie e-mailem


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | Przypisz e-mail |


### x hub account bind email

Przypisz e-mail


- **Użycie**:

```sh
x hub account bind email <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres e-mail |


### x hub account delete

Usuń konto (nieodwracalne)


- **Użycie**:

```sh
x hub account delete
```