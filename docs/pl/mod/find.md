---
url: /pl/mod/find.md
---
# x find

100 % zgodne z natywnymi wyrażeniami find, automatycznie przycina katalogi generujące szum, aby przyspieszyć wyszukiwanie. Domyślnie wyklucza katalogi ukryte, node_modules i __pycache__. W $HOME automatycznie wyklucza katalogi systemowe, aby uniknąć okien uprawnień.


::: tip
Uwaga! Trzy wymiary przycinania: (1) ukryte katalogi — główne źródło szumu; reguła zbiorcza dla .* oraz --unhide zwalniają wskazane katalogi; (2) szum projektu — domyślnie tylko node_modules i __pycache__, --prune dodaje kolejne; (3) HOME — katalogi systemowe są wykluczane automatycznie (macOS: Applications, Library itd.), aby uniknąć okien uprawnień; działa tylko wtedy, gdy katalog główny wyszukiwania to $HOME, wyłączane przez --no-homeprune.
:::

::: tip
--prune i --unhide obsługują separator : dla wielu wartości: --prune vendor:venv jest równoważne --prune vendor --prune venv.
:::

::: tip
W projektach git lepiej korzystać z git ls-files i git grep, ponieważ zapewniają szybsze wyszukiwanie indeksowane. Do wyszukiwania w całym systemie użyj mdfind (macOS) lub locate (Linux).
:::

::: tip
Do wyszukiwania BFS (wszerz) użyj x bfind — korzysta z tych samych reguł przycinania, a wyniki są sortowane według głębokości (najpierw płytkie). Domyślna głębokość to 3, regulowana opcją -d.
:::

::: tip
Zasada: find ROOT ! \( [kontrola ukrytych katalogów] -prune -o &lt;element1&gt; -prune -o &lt;element2&gt; -prune ... \) [wyrażenie użytkownika]. Trzy wymiary to model myślowy: --prune przyjmuje dowolną nazwę katalogu, także ukrytą, i tworzy osobny warunek przycinania. Jeśli --unhide i --prune wskazują na ten sam ukryty katalog, i tak zostanie wykluczony.
:::


## Przykłady

Szukaj plików .ts (automatycznie wyklucza ukryte katalogi i szum)

```sh
x find . -name "*.ts"
```

Zachowaj .vscode i .claude, szukaj plików json

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

Dodaj build i release do listy wykluczeń

```sh
x find --prune build:release -- . -name "*.go"
```

Szukaj plików json w HOME, wyłącz przycinanie HOME

```sh
x find --no-homeprune ~ -name "*.json"
```

Zresetuj listę przycinania, wyklucz build i release

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

Wszystkie trzy wymiary wyłączone, równoważne czystemu find

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## Użycie

```sh
x find
```