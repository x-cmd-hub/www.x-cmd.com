---
url: /pl/mod/discord/send.md
---
# x discord send

Wysyłanie wiadomości

## Przykłady

Wyślij wiadomości tekstowe na swoim Discordzie

```sh
x discord send <content>
```

Prześlij lokalny plik na swój Discord

```sh
x discord send file <file_path>
```

## Użycie

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--text` |  | Wysyłanie wiadomości tekstowych |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--file` | Wyślij lokalny plik |
| `--card` | Wysyłanie wiadomości typu karta |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | Wyślij surowy JSON |


### x discord send --raw

Wyślij surowy JSON


- **Przykłady**:

Wyślij wiadomości markdown do grupy Discorda

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

Odczytanie danych JSON z pliku i wysłanie wiadomości

```sh
cat markdown.json | x discord send --raw -
```

- **Użycie**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Oryginalna treść wysłanej wiadomości JSON. Dane JSON można odczytywać ze standardowego wejścia, używając "-" |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json`, `-j` | Wyjście w formacie JSON |
| `--webhook` | Webhook używany przez wskazaną grupę botów do wysyłania wiadomości |
