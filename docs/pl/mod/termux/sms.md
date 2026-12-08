---
url: /pl/mod/termux/sms.md
---
# x termux sms

Zarządzanie SMS w urządzeniu mobilnym.

## Przykłady

wyślij wiadomość tekstową

```sh
x termux sms send -n <telephone number> <content>
```

Odczytaj i wypisz zawartość SMS

```sh
x termux sms ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | wysyłanie wiadomości tekstowej. |
| [x termux sms ls](#x-termux-sms-ls) | Odczytaj i wypisz zawartość SMS (domyślnie z użyciem fzf dla ładniejszego wyglądu). |


### x termux sms send

wysyłanie wiadomości tekstowej.


- **Użycie**:

```sh
x termux sms send <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości SMS. |


### x termux sms ls

Odczytaj i wypisz zawartość SMS (domyślnie z użyciem fzf dla ładniejszego wyglądu).


- **Użycie**:

```sh
x termux sms ls
```