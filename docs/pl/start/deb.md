---
url: /pl/start/deb.md
---

# Proces budowania pakietu DEB x-cmd

Aby społeczności Debiana i deweloperom recenzującym (Maintainerzy / Sponsorzy) dać jaśniejszy obraz obecnego stanu pakowania `x-cmd`, oto pełny przepływ pracy, którego używamy do budowania samodzielnych, dystrybuowalnych pakietów `.deb`.

Z uwagi na naturę `x-cmd` jako narzędzia czysto shellowego stosujemy obecnie podejście oparte na bezpośrednim budowaniu przez `dpkg-deb`. Tego procesu używamy przede wszystkim po to, by udostępniać na naszej oficjalnej stronie znormalizowane binarne pakiety instalacyjne.

Oto szczegółowe kroki budowania:

### 1. Przygotuj kod źródłowy i katalog budowania

Najpierw pobieramy najnowszy pakiet źródłowy `x-cmd`. W środowisku budowania tworzymy dedykowany katalog bazowy i ściśle przestrzegamy Linux Filesystem Hierarchy Standard (FHS), ustalając odpowiednią strukturę katalogów (na przykład `usr/bin/`), a następnie umieszczamy podstawowe skrypty shella i powiązane zasoby w odpowiednich ścieżkach docelowych.

### 2. Skonfiguruj metadane (`DEBIAN/control`)

W katalogu bazowym tworzymy katalog `DEBIAN` i zapisujemy najważniejszy plik `control`. Plik ten szczegółowo deklaruje podstawowe informacje o `x-cmd`, w tym:

* **Package**: nazwa pakietu i numer wersji.
* **Architecture**: ze względu na wieloplatformowy charakter czystych skryptów shella architektura jest ustawiona na `all`.
* **Depends**: ściśle deklaruje wymagane zależności uruchomieniowe (takie jak `bash` i niezbędne narzędzia systemowe), aby zapewnić poprawne rozwiązywanie zależności przy instalacji przez APT.

### 3. Skonfiguruj skrypty cyklu życia (`DEBIAN/postinst` i `postrm`)

Aby zapewnić sprawne działanie podczas instalacji i odinstalowania, zapisujemy odpowiednie skrypty haków:

* **`postinst`**: wykonuje się po rozpakowaniu pakietu, służy do inicjalizacji zmiennych środowiskowych lub konfiguracji wymaganych uprawnień.
* **`postrm`**: zapewnia przywrócenie środowiska systemowego do pierwotnego stanu podczas odinstalowania, sprzątając nieużywane konfiguracje pozostałościowe.

### 4. Dodaj pliki standardowe (`DEBIAN/changelog` i `copyright`)

Rozumiemy wagę zgodności z open source i śledzenia wersji. Dlatego w katalogu `DEBIAN/` utrzymujemy jednocześnie:

* **`changelog`**: zapisuje historię kolejnych wersji i najważniejsze zmiany.
* **`copyright`**: jasno deklaruje licencję open source x-cmd oraz prawa autorskie do kodu, zapewniając zgodność z podstawowymi standardami społeczności open source.

### 5. Wykonaj bezpieczne budowanie (`dpkg-deb`)

Gdy wszystkie pliki i metadane są gotowe, do ostatecznego pakowania używamy następującego polecenia:

```bash
dpkg-deb --root-owner-group --build x-cmd
```

### 6. Wykonaj kontrolę zgodności (`lintian`)

Po wygenerowaniu ostatecznego pakietu binarnego regularnie używamy do skanowania oficjalnego narzędzia kontroli jakości od Debiana:

```bash
lintian x-cmd.deb
```

Iteracyjnie poprawiamy ostrzeżenia i błędy zgłaszane przez `lintian`, aby struktura i składnia pakietu spełniały wymagania.
