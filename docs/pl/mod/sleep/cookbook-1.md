---
url: /pl/mod/sleep/cookbook-1.md
---

# Zadania cykliczne bez Crontab | x sleep

Musisz uruchamiać zadanie cyklicznie, ale nie chcesz konfigurować Crontaba? Jego składnia jest myląca i łatwo ją pomylić.

`x sleep` to narzędzie do zadań cyklicznych z x-cmd. **Crontab nie jest potrzebny** — jedno polecenie obsługuje twoje zadania cykliczne.

## Szybki start

```bash
# Uruchamiaj polecenie co 5 sekund
x sleep schd -i 5s -- echo "tick"

# Uruchamiaj polecenie co 5 sekund, zatrzymaj po 10 uruchomieniach
x sleep schd -i 5s -n 10 -- echo "tick"

# Uruchamiaj skrypt kopii zapasowej co godzinę
x sleep schd -i 1h -- backup.sh
```

- Naciśnij `Ctrl + C`, aby zatrzymać zadanie cykliczne.
- Format czasu: `s` (sekundy), `m` (minuty), `h` (godziny), `d` (dni)

## Typowe zastosowania

### Przypadek użycia 1: cykliczne przypomnienie (co 25 minut)

```bash
x sleep schd -i 25m -- say "Zrób sobie przerwę"
```

:::tip
użytkownicy macOS: polecenie `say` może dać ci głosowe przypomnienie, żeby zrobić przerwę!
:::

### Przypadek użycia 2: testowanie w pętli (co 10 sekund)

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` oznacza automatyczne zatrzymanie po 5 uruchomieniach.

### Przypadek użycia 3: monitorowanie logów (co sekundę)

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Porównanie z Crontabem

| Wymaganie | Crontab | x sleep schd |
|-------------|---------|--------------|
| Co 5 sekund | ❌ Nieobsługiwane | `x sleep schd -i 5s cmd` |
| Co minutę | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| Co godzinę | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| Codziennie o północy | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## Najczęściej zadawane pytania

### Q: Czym różni się to od Crontaba?

Główne różnice:
- **Prościej**: nie musisz pamiętać złożonej składni czasu
- **Poziom sekund**: najmniejszą jednostką Crontaba są minuty, schd obsługuje sekundy
- **Tymczasowo**: nie trzeba edytować plików konfiguracyjnych, świetnie sprawdza się przy zadaniach tymczasowych
- **Można zatrzymać**: naciśnij Ctrl+C w dowolnej chwili, Crontab wymaga ręcznego usunięcia

### Q: Czy zadanie się zatrzyma, jeśli zamknę okno?

Tak, zatrzyma się. `x sleep schd` działa jako proces pierwszoplanowy i kończy się po zamknięciu okna. Aby uruchomić go w tle, połącz go z `nohup`:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```
