---
url: /pl/mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

Pokaż stan usługi bramy


::: tip Domyślnie używa przyjaznego blokowego formatu z Overview / Heartbeat / IM Connections / Cron Jobs.
Dla wyjścia czytelnego maszynowo użyj `x claw status --yaml`.
:::


## Przykłady

Scenariusz: Szybko sprawdzić, czy brama działa, i przejrzeć połączenia IM oraz stan Agentów

```sh
x claw status
```

Scenariusz: Wygeneruj YAML do parsowania przez skrypt

```sh
x claw status --yaml
```

## Użycie

```sh
x claw status [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yaml` | Wypisz YAML czytelny maszynowo (tak samo jak wcześniejsze zachowanie x claw status) |
