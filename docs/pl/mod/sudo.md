---
url: /pl/mod/sudo.md
---
# x sudo

Otacza sudo/doas/su, aby uruchamiały polecenia z podwyższonymi

uprawnieniami, zachowując PATH i zmienne środowiskowe użytkownika w

procesie uprzywilejowanym.


::: tip Kolejność awaryjna: najpierw sudo, następnie doas, a na końcu su.
Jeśli uwierzytelnianie sudo się nie powiedzie, pyta, czy ponowić przez su.
:::

::: tip su a sudo: su jest uruchamiane przez `su <user> -s /bin/sh <script>`,
wymaga hasła root (a nie hasła użytkownika) i domyślnie przełącza się na root.

Użyj --suuser, aby wskazać użytkownika; domyślnie jest to root.
:::

::: tip Dlaczego x sudo zamiast samego sudo: np. zainstalowałeś jq przez `x env use jq`
w HOME, `sudo jq` kończy się błędem "command not found", bo sudo resetuje PATH.

`x sudo jq` działa, ponieważ PATH jest zachowany. To samo dotyczy dowolnego

oprogramowania zainstalowanego w HOME (node, python itd.).
:::


## Przykłady

Edytuj systemowy plik hosts z uprawnieniami root

```sh
x sudo vim /etc/hosts
```

Zaktualizuj indeks pakietów (automatycznie wybiera sudo/doas/su)

```sh
x sudo apt update
```

Uruchom jako wskazany użytkownik za pomocą su

```sh
x sudo --suuser admin whoami
```

Uruchom polecenie x-cmd przez sudo (z zachowaniem PATH)

```sh
x sudo hostname set myhost
```

## Użycie

```sh
x sudo <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Polecenie i argumenty do uruchomienia z podwyższonymi uprawnieniami |
