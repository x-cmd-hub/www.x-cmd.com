---
url: /pl/mod/discord/bot.md
---
# x discord bot

Wysyłanie wiadomości

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x discord bot send](#x-discord-bot-send) | Wysyłanie wiadomości |


### x discord bot send

Wysyłanie wiadomości


- **Przykłady**:

Wyślij wiadomości tekstowe na swoim Discordzie

```sh
x discord bot send <content>
```

Prześlij lokalny plik na swój Discord

```sh
x discord bot send file <file_path>
```

- **Użycie**:

```sh
x discord bot send [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--raw` |  |
| `--text` | Wysyłanie wiadomości tekstowych |
| `--file` | Prześlij lokalny plik |
| `--card` | Wysyłanie wiadomości typu karta |
