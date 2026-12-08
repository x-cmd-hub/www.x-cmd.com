---
url: /pl/mod/slash.md
---
# x slash

Automatycznie skanuje polecenia i umiejętności z wielu katalogów narzędzi agenta, rejestrując je jako /command uruchamiane bezpośrednio z shella.

Skanowane katalogi: .claude, .agents, .codex, .config/opencode, .openclaw

Obsługuje zarówno format commands/*.md, jak i skills/*/SKILL.md.

Wykonywane przez x agent request, bez ograniczenia do konkretnej platformy agenta.

## Przykłady

Wczytaj skompilowane slash commands

```sh
x slash init
```

Wypisz wszystkie zarejestrowane slash commands

```sh
x slash ls
```

Pokaż konfigurację rejestracji polecenia review

```sh
x slash get review
```

Włącz polecenie review

```sh
x slash enable review
```

Wyłącz polecenie review

```sh
x slash disable review
```

Sprawdź i automatycznie przywróć konfigurację

```sh
x slash check
```

Uruchom slash command przez x slash run

```sh
x slash run review "Check the changes in this PR"
```

Przykład: sprawdź bieżące zmiany w kodzie

```sh
/review "Check the changes in this PR"
```

Przykład: uprość i zrefaktoruj złożony kod

```sh
/simplify "This logic is too complex"
```

Przykład: przeprowadź audyt bezpieczeństwa

```sh
/security-review "Audit the authentication module"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x slash init](/pl/mod/slash/init.md) | Wczytaj skompilowane slash commands przy starcie shella |
| [x slash ls](/pl/mod/slash/ls.md) | Wypisz wszystkie zarejestrowane slash commands |
| [x slash compile](/pl/mod/slash/compile.md) | Skompiluj kod funkcji shella |
| [x slash cat](/pl/mod/slash/cat.md) | Pokaż zawartość bieżącego pliku konfiguracyjnego |
| [x slash check](/pl/mod/slash/check.md) | Sprawdź i automatycznie przywróć konfigurację |
| [x slash get](/pl/mod/slash/get.md) | Pobierz konfigurację wskazanego slash command |
| [x slash enable](/pl/mod/slash/enable.md) | Włącz wskazane slash command(y) |
| [x slash disable](/pl/mod/slash/disable.md) | Wyłącz wskazane slash command(y) |
| [x slash run](/pl/mod/slash/run.md) | Uruchom wskazany slash command przez x agent request |
