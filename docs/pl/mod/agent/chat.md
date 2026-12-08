---
url: /pl/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

Uruchom interaktywną rozmowę z AI z ponownym użyciem sesji i powiązaniem workspace


::: tip chat to tryb interaktywnej rozmowy uruchamiający natywny interfejs narzędzia AI
Idealny do wieloetapowej komunikacji, stopniowego wyjaśniania i eksploracji w czasie rzeczywistym
:::

::: tip
--workspace wiąże katalog roboczy; AI uruchamia się w nim i odczytuje AGENTS.md

--reference-workspace odwołuje się do zewnętrznego workspace jako kontekstu tylko do odczytu
:::


## Przykłady

Przykład: uruchom interaktywny czat z AI

```sh
x agent chat
```

Przykład: uruchom czat wewnątrz workspace

```sh
x agent chat --workspace ./myproject
```

Przykład: wyłącz tryb rozumowania, aby oszczędzić tokeny

```sh
x agent chat --no-thinking
```

## Użycie

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Opcjonalna zawartość początkowego promptu, wysyłana przed wejściem do interfejsu interaktywnego |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--harness` |  | Określ narzędzie AI (nadpisuje konfigurację domyślną) |
| `-f`, `--file` |  | Dołącz plik do początkowego promptu (można użyć wielokrotnie) |
| `--workspace` |  | Powiąż katalog roboczy; AI uruchamia się w nim i odczytuje kontekst |
| `--reference-workspace` |  | Odwołaj się do zewnętrznego workspace jako kontekstu tylko do odczytu |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--pipe` | Odczytaj zawartość ze stdin/potoku, aby dodać ją do początkowego promptu |
| `--no-thinking` | Pomiń proces rozumowania AI i wyświetl wynik bezpośrednio (oszczędza tokeny) |
