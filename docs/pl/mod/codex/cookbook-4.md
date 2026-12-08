---
url: /pl/mod/codex/cookbook-4.md
---

# `x codex skill` - Agreguje mądrość społeczności, dzięki czemu Twój asystent AI natychmiast opanowuje możliwości parsowania i automatyzacji.

**Skill** to rozszerzenie możliwości asystenta AI. Jeśli uznać duży model za „mózg", to Skill jest jego „skrzynią narzędziową". Za pomocą polecenia `x codex skill` możesz szybko pozyskać gotowe skills (takie jak parsowanie dokumentów, analiza kodu, wywołania API itd.) ze społeczności x-cmd i bezproblemowo włączyć je w swój przepływ pracy.

## Odkrywanie skills: poznaj mądrość społeczności

Zanim zaczniesz, możesz przejrzeć gotową bibliotekę skills w społeczności x-cmd. Te skills zostały głęboko zoptymalizowane pod różne scenariusze zwiększające produktywność.

```bash
# Wypisz listę Agent Skills udostępnianych przez społeczność
x codex skill ll
```

![1](/pl/image/mod/codex.4_1.webp)

- Rozpoznaj identyfikatory: lista wyświetli identyfikatory takie jak anthropics/docx (parsowanie Worda) czy anthropics/frontend-design (projektowanie frontendu).

- Zobacz szczegóły: to polecenie pozwala szybko znaleźć odpowiedni Skill do bieżącego zadania.

## Instalowanie skills: plug and play

Gdy znajdziesz skill spełniający potrzeby projektu, użyj polecenia add, aby uzyskać „ulepszenie jednym kliknięciem".

```bash
# Dodaj skill głębokiego parsowania docx do bieżącego projektu
x codex skill add anthropics/docx
```

- Działanie automatyczne: to polecenie automatycznie utworzy katalog `.codex/skills` i pobierze do niego powiązane pliki skilla anthropics/docx.
- Wczytywanie bez konfiguracji: nie trzeba modyfikować żadnej konfiguracji globalnej. Gdy uruchomisz x codex, AI automatycznie przeskanuje ten katalog i „obudzi" odpowiednie możliwości.

## Zarządzanie skills: dbaj o lekkość projektu

Wraz z rozwojem projektu może być potrzebne uporządkowanie lub odświeżenie skrzyni narzędzi.

### Wypisanie zainstalowanych skills

Sprawdź, jakie „supermoce" ma AI w bieżącym środowisku projektu:

```bash
x codex skill ls
```

### Usuwanie zbędnych skills

Utrzymuj projekt w porządku i unikaj zakłóceń, zbyt dużej liczby skills utrudniających AI przetwarzanie prostych zadań:

```bash
x codex skill rm anthropics/docx
```

## Najczęściej zadawane pytania (FAQ)

### P: Czy mogę dostosowywać skills?

Oczywiście! Wystarczy utworzyć folder w `.codex/skills` i napisać w nim skrypt wykonawczy oraz SKILL.md.

### P: Czy mogę dodawać skills bezpośrednio z adresu URL repozytorium GitHub?

Polecenie `x codex skill add` jest wciąż rozwijane i w przyszłości będzie obsługiwać dodawanie skills bezpośrednio przez adres URL repozytorium GitHub lub prywatne repozytorium Git.
