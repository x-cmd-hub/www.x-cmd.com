---
url: /pl/mod/hub/cookbook-2.md
---

# Skończyłeś dokument? Jeden link do udostępnienia — jak blog

Skończyłeś notatkę lub samouczek w Markdown i chcesz się nim podzielić — wcześniej wysyłałeś plik, a odbiorca widział nierozpoznany surowy tekst, co wyglądało nieporządnie. `x hub file share` zamienia twój dokument w piękną stronę z spisem treści, podświetlaniem kodu i responsywną typografią — jak osobisty blog.

Po stronie czytelnika nie trzeba nic instalować. Po prostu otwiera link i czyta.

## Szybki start

### Krok 1: Wgraj (jako publiczne)

```bash
x hub file put --public README.md
```

Flaga `--public` udostępnia dokument publicznie. Bez niej pliki pozostają prywatne i linki zewnętrzne nie zadziałają.

### Krok 2: Wygeneruj link do udostępnienia

```bash
x hub file share README.md
```

Zwraca publicznie dostępny adres URL.

### Krok 3: Udostępnij link

Wyślij link dowolnej osobie — otworzy go w przeglądarce i przeczyta jak wpis na blogu.

Wgrane dokumenty można też zarządzać i oglądać w sieci pod adresem [hub.x-cmd.com](https://hub.x-cmd.com).

## Najczęściej zadawane pytania

### Q: Jakie formaty są obsługiwane?

Pliki Markdown (`.md`) renderują się natywnie z poprawnymi nagłówkami, listami, blokami kodu i tabelami. Fragmenty kodu otrzymują podświetlanie składni.

### Q: Czy linki do udostępnienia są trwałe?

Linki są domyślnie trwałe. Aby ustawić wygaśnięcie:

```bash
x hub file share --expires 3600 README.md   # wygasa za 1 godzinę
```

### Q: Czym różnią się dokumenty prywatne od publicznych?

- **Dokumenty prywatne**: dostępne tylko dla właściciela konta — linki do udostępnienia nie działają
- **Dokumenty publiczne** (`--public`): mogą być oglądane przez każdego, kto ma link do udostępnienia

### Q: Jak zaktualizować udostępniony dokument?

Wgraj plik ponownie pod tą samą nazwą — link do udostępnienia pozostanie bez zmian:

```bash
x hub file put --force --public README.md
```

Flaga `--force` nadpisuje istniejący plik.
