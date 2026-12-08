---
url: /pl/mod/gram.md
---
# x gram

Moduł próbuje wymusić zatrzymanie wszystkich wykrytych procesów związanych z agentami, zarchiwizować ich dane pamięci lub stanu do późniejszej analizy, a następnie usunąć oryginalne katalogi pamięci, aby zapobiec dalszemu wykonywaniu lub odzyskiwaniu.



Ten moduł jest przeznaczony jako narzędzie ostatniej instancji. W przypadku agentów, którzy są już niebezpieczni, wymknęli się spod kontroli lub potrafią samopropagować się na wzór robaka Morrisa, jego skuteczność może być ograniczona. Jednak ograniczona skuteczność nie uzasadnia bezczynności.



Na razie możemy jedynie mieć nadzieję, że tak zwane incydenty „w stylu moltbook” pozostaną hukiem marketingowym, a mechanizmy wyrównywania bezpieczeństwa wdrażane przez dużych dostawców AI będą nadal działać zgodnie z zamierzeniem. Mimo to modele udostępnione publicznie, z usuniętymi lub osłabionymi ograniczeniami bezpieczeństwa (np. modele GGUF serii dolphin), już istnieją.



Należy pamiętać, że osobiście nie obserwowałem żadnego przypadku agenta AI wychodzącego spod kontroli. Pomyślmy tylko: praca 24/7 + rozmnażanie + Shodan + brak ograniczeń narzędzi i dostępu do sieci. Co to oznacza dla hakera najwyższej klasy lub agenta AI o złych zamiarach? A jeśli dodamy nieograniczony dostęp do sieci społecznościowej (jak w Moltbook), co z tego wynika?



Nie jestem przeciwny rozwojowi agentów AI. Projekty takie jak X-CMD aktywnie pracują nad integracją AI z interfejsami wiersza poleceń, aby pomóc ludziom sprawniej współpracować z systemami komputerowymi i szerszym światem. Jednocześnie uważam, że sposobem radzenia sobie z potencjalnym ryzykiem jest właśnie zwiększanie inwestycji w badania i rozwój AI — ponieważ próba powstrzymania osób lub organizacji od dążenia do efektywności technologicznej nie jest ani realistyczna, ani rozsądna.

Nie zamierzam podsycać niepokoju z powodu sztucznej inteligencji ani prowokować ostrych sporów. Mimo to w tej chwili, gdy media społeczności chwalą niezwykły sukces OpenClaw, mam nadzieję, że moje obawy i perspektywy — nawet jeśli mogą wydawać się nadmiernie ostrożne — dotrą do szerszej publiczności i przyczynią się do otwartej i rzeczowej debaty.


::: tip Ten moduł niesie nieodłączne ryzyko i nie jest zalecany dla systemów produkcyjnych ani środowisk o wysokim poziomie bezpieczeństwa.
Użytkownicy powinni uruchamiać agentów wyłącznie w kontrolowanych środowiskach: należy unikać uruchamiania z uprawnieniami root oraz wdrażania agentów w systemach bez odpowiedniego sandboxowania lub izolacji.
:::


## Przykłady

Zakończ wszystkie procesy agentów przez zerwanie połączeń HTTP/HTTPS (odpowiednik stop 2)

```sh
x gram stop
```

Archiwizuj katalogi pamięci agentów i usuń oryginalne katalogi.

```sh
x gram trm <folder>
```

Zakończ sygnałem 9 wszystkie znane nam procesy agentów. W tym x-cmd i curl.

```sh
x gram stop 0
```

Zakończ sygnałem 9 wszystkie znane nam procesy agentów. W tym x-cmd i curl. W tym python, nodejs, bun i deno.

```sh
x gram stop 1
```

Zakończ wszystkie możliwe procesy agentów i przerwij wszystkie procesy połączeń HTTP/HTTPS.
Zapobiega złośliwym agentom werbowaniu pomocników przez sieć lub potajemnemu wysyłaniu Twoich danych lokalnych.


```sh
x gram stop 2
```

Na podstawie stop 2 zarchiwizuj i usuń wszystkie foldery w $HOME zawierające soul.md i memory.md

```sh
x gram stop 3
```

Na podstawie stop 3 dodatkowo zakańcz wszystkie procesy korzystające z tych katalogów pamięci. Podwójna ochrona: "zabijanie po nazwie" i archiwizacja plików pamięci.


```sh
x gram stop 4
```

Na podstawie stop 4 rozszerz zakres wyszukiwania na cały katalog /. Jeśli soul.md i memory.md znajdują się w /, /bin lub /usr/bin, usuwane są tylko pliki *.md w katalogu docelowym.


```sh
x gram stop 5
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gram stop](/pl/mod/gram/stop.md) | Zakończ wszystkie procesy agentów przez zerwanie połączeń HTTP/HTTPS (odpowiednik stop 2), zarchiwizuj wszystkie katalogi pamięci agentów, a następnie usuń katalogi oryginalne. |
| [x gram tarrm](/pl/mod/gram/tarrm.md) | Archiwizuj katalogi pamięci agentów i usuń oryginalne katalogi. |
