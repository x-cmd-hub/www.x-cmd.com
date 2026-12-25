---
url: /pl/mod/hub/cookbook-1.md
---

# Bez USB, bez Gita — skrypty w chmurze, x me:script.sh działa wszędzie

Skończyłeś skrypt na jednej maszynie, a na innej po prostu otwierasz terminal i uruchamiasz `x me:dev.sh`, żeby kontynuować w miejscu, w którym skończyłeś. Bez pendrive'a, bez Gita, bez tarcia — o ile maszyna ma x-cmd, twój skrypt już tam czeka.

To właśnie daje `x hub`: skrypty w chmurze i jedno polecenie do uruchomienia.

## Szybki start

### Krok 1: Zaloguj się

```bash
x hub login
```

Obsługuje logowanie przez GitHub lub WeChat. Konto powstaje automatycznie przy pierwszym użyciu.

### Krok 2: Wgraj swój skrypt

```bash
x hub file put example.sh me:example.sh
```

Wgrywa lokalny `example.sh` do chmury pod ścieżką `me:example.sh` (`me:` to skrót twojej nazwy użytkownika).

### Krok 3: Pobierz z chmury i uruchom

```bash
x me:example.sh
```

x-cmd automatycznie pobiera skrypt z chmury i wykonuje go lokalnie — działa to dokładnie jak uruchomienie skryptu z dysku.

## Najczęściej zadawane pytania

### Q: Jak działa ścieżka pliku w chmurze?

W `me:example.sh` zapis `me:` to skrót twojej nazwy użytkownika — odpowiednik `your-username:example.sh`. Gdy udostępniasz plik koledze, zamień `me` na swoją rzeczywistą nazwę użytkownika (na przykład `u-123456:example.sh`).

### Q: Jak kolega ma uruchomić mój skrypt, jeśli nie ma x-cmd?

Poproś go o instalację — jedno polecenie:

```bash
eval "$(curl https://get.x-cmd.com)"
```

Po instalacji może uruchomić `x u-xxx:script.sh` z twoim skryptem.

### Q: Czym różnią się pliki prywatne od publicznych?

Domyślnie wgrane pliki są prywatne (widzisz je tylko ty). Aby je udostępnić, dodaj `--public` przy wgrywaniu:

```bash
x hub file put --public example.sh me:example.sh
```

Uwaga: nawet z `--public` to tylko ty możesz uruchomić `x me:script.sh`. Żeby kolega mógł uruchomić twój skrypt, musisz podać mu swoją nazwę użytkownika.
