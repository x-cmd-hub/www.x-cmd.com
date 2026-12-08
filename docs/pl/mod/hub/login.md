---
url: /pl/mod/hub/login.md
---
# x hub login

Logowanie / rejestracja konta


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


## Przykłady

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

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | Logowanie kodem QR WeChat |
| [x hub login wechat](#x-hub-login-wechat) | Logowanie do WeChat przez stronę internetową |
| [x hub login github](#x-hub-login-github) | Logowanie do GitHub przez stronę internetową |
| [x hub login email](#x-hub-login-email) | Logowanie e-mailem (wymaga wcześniejszego powiązania adresu e-mail) |
| [x hub login verify](#x-hub-login-verify) | Ręcznie sprawdzić, czy logowanie się zakończyło (użyj po zakończeniu automatycznego odpytywania) |


### x hub login wxqr

Logowanie kodem QR WeChat


- **Użycie**:

```sh
x hub login wxqr
```

### x hub login wechat

Logowanie do WeChat przez stronę internetową


- **Użycie**:

```sh
x hub login wechat
```

### x hub login github

Logowanie do GitHub przez stronę internetową


- **Użycie**:

```sh
x hub login github
```

### x hub login email

Logowanie e-mailem (wymaga wcześniejszego powiązania adresu e-mail)


- **Użycie**:

```sh
x hub login email
```

### x hub login verify

Ręcznie sprawdzić, czy logowanie się zakończyło (użyj po zakończeniu automatycznego odpytywania)


- **Użycie**:

```sh
x hub login verify <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Token logowania (opcjonalnie, domyślnie token z ostatniego odpytywania) |
