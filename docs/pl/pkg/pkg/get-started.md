---
url: /pl/pkg/get-started.md
---

# Pierwsze kroki z pakietem X-CMD

## Cel

X-CMD pkg powstało, aby rozwiązać następujące problemy:

1. Zapewnić modułom X-CMD bezpieczne, niezawodne i wydajne wsparcie dla narzędzi binarnych
2. Zapewnić lekkie pobieranie i instalowanie narzędzi binarnych inżynierom bez uprawnień ( dostępu root)
3. Zagwarantować dostępność użytkownikom chińskim w Chinach — specjalne rozwiązania hostingu i przyspieszenia

## Moduł `env`

W trakcie implementacji umieściliśmy dużą część logiki zarządzania instalacją pakietów w module `pkg`. Poza tym dodaliśmy do `pkg` wiele funkcji. Na przykład koncepcja `sphere` (pkgsphere, inspirowana biosferą II) pozwala użytkownikom instalować `pkg` w różnych `spheres`.
<br>Użytkownicy mogą aktywować odpowiednie środowisko `sphere` zależnie od potrzeb — ta funkcja będzie lepiej wspierana w przyszłych modułach, takich jak [`ws`](/pl/mod/ws.md).

**Moduł `pkg` jest dość złożony — dlatego wprowadziliśmy moduł [env](/pl/mod/env.md), który ma prostszy interfejs i prostsze pojęcia:**

<div style="white-space: nowrap;">

| Opis | Polecenie |
|-------------|---------|
| Interaktywne przeglądanie pakietów do zainstalowania | [x env](/pl/mod/env.md) |
| Przeglądanie zainstalowanych pakietów | [x env ls](/pl/mod/env/ls.md) |
| Instalacja pakietu | [x env use](/pl/mod/env/use.md) &lt;package> |
| Odinstalowanie pakietu<br>Zwolnienie miejsca | [x env unuse](/pl/mod/env/unuse.md) &lt;package> <br> [x env gc](/pl/mod/env/gc.md) &lt;package> |
| Instalacja i użycie pakietu tylko w bieżącej powłoce | [x env try](/pl/mod/env/try.md) &lt;package> <br> [x env untry](/pl/mod/env/untry.md) &lt;package> |

</div>

## Ogólne użycie

Dla często używanych pakietów, na przykład [jq](/pl/pkg/jq.md):

1. **Użycie bezpośrednie**: uruchom za pomocą `x jq`
2. **Instalacja globalna**: po `x env use jq` używaj polecenia `jq`
3. **Instalacja tymczasowa**: po `x env try jq` używaj polecenia `jq` (działa w bieżącej sesji powłoki, po zmodyfikowaniu bieżącej zmiennej środowiskowej PATH)

## Instrukcje użycia

1. Zwykle użytkownik nie musi używać `env` ani `pkg`, aby instalować oprogramowanie; wystarczy `x <package_name>`, a x-cmd **pobierze pakiet oprogramowania na żądanie** i uruchomi go bezpośrednio. <br> **Ale pamiętaj, że nie instaluje to oprogramowania**, czyli nie można go używać bezpośrednio jako `<package_name>`. W tym trybie oprogramowanie można wywoływać wyłącznie przez `x <package_name>`, <u>tryb ten jest wygodny i nie zaśmieca środowiska użytkownika</u>.
2. Użytkownik może też zdecydować się na instalację. Na przykład `x env try jq` instaluje `jq` w bieżącym środowisku, dzięki czemu można używać `jq` jako `<package_name>`. Oprogramowanie zainstalowane w ten sposób zmienia zmienne środowiskowe bieżącej powłoki, ale nie wpływa na inne powłoki.
3. Instalacja globalna przez `x env use jq` dodaje plik wykonywalny `jq` do katalogu bin x-cmd (katalog ten jest automatycznie dodawany do `$PATH` przy ładowaniu x-cmd), więc od tego momentu inne powłoki też mogą go używać.

W sytuacji 3 wyżej wyjątków jest bardzo mało — oprogramowanie wymagające ustawienia zmiennych środowiskowych po instalacji <u>musi też spełniać wymagania dotyczące zmiennych środowiskowych</u>.
<br>Na przykład wczesne wersje środowiska Java wymagają ustawienia `JAVA_HOME`.
<br>Wtedy tylko bieżąca powłoka (ta, która wywołała `x env use`) i każda powłoka uruchomiona później wczytają odpowiednie zmienne środowiskowe; pozostałe powłoki rozpoznają jedynie obecność pliku wykonywalnego Java, ale nie będą miały skonfigurowanego `JAVA_HOME`. W takiej sytuacji użytkownik może uruchomić ponownie odpowiednią powłokę albo użyć `x env boot java`.

Opisany powyżej proces projektowania jest złożony, ale nieunikniony. Dla większości użytkowników wystarczy `x <package_name>`. Ci, którzy muszą zarządzać wieloma wersjami wielu programów i których oprogramowanie ma wymagania dotyczące zmiennych środowiskowych (a jest ich niewiele), zobaczą, że x-cmd rozwiązuje ten problem właściwie: ujawnia go i częściowo rozwiązuje w najwydajniejszy i najjaśniejszy sposób. Pozostała złożoność (elastyczność), która wymaga dostosowania i decyzji użytkownika, nadal pozostaje w gestii użytkownika.

---

**Dla niektórych `pkg` udostępniamy nawet moduły o tej samej nazwie, żeby rozszerzyć możliwości:**

- Na przykład planujemy niedawno wzbogacić jq o AI, dlatego udostępniamy moduł [jq](/pl/mod/jq.md).
- Użytkownik może wywołać moduł jq bezpośrednio przez `x jq`, co użyje systemu pakietów x-cmd do pobrania pakietu jq na żądanie; wzbogacenia zostaną nałożone na plik wykonywalny jq, korzystając z możliwości x-cmd.
- Jeśli użytkownik chce wywołać natywny jq, może zainstalować pakiet bezpośrednio przez `jq`. Jeśli potrzebna jest instalacja:
    - Można użyć `x env use jq` albo `x env try jq`
    - Albo użyć [`x install jq`](/pl/install/jq.md): x-cmd postara się znaleźć najbardziej odpowiednią metodę instalacji za pomocą modułu [install](/pl/mod/install.md).
