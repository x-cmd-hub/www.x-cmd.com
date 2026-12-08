---
url: /pl/mod/python.md
---
# x python

Rozszerzona komenda python


::: info Rozszerza opcje 'python'.
Więcej informacji znajdziesz na stronie https://docs.python.org/ .

Więcej informacji uzyskasz za pomocą `x python --help`.
:::

## Wprowadzenie



Moduł Python jest poświęcony poprawie wygody pracy użytkowników Pythona w wierszu poleceń.



## Dążenie do spójności



Staramy się zachować spójność z poleceniem `python`. Niektóre ulepszenia mogą jednak powodować różnice, na przykład:


1. `x python me:hi.py`: Moduł Python spróbuje najpierw pobrać plik z huba do katalogu lokalnego, a dopiero potem go wykona.
2. W związku z ulepszeniem z punktu 1, aby uruchomić plik `me:hi.py` z bieżącego katalogu, musisz dodać `./` na początku: `x python ./me:hi.py`.
3. Uznajemy, że nazwy katalogów zawierające ":" są skrajnie rzadkie, dlatego zaprojektowaliśmy to w ten sposób.



## Dodanie funkcjonalności GPT



Jeśli chcesz dowiedzieć się, jak osiągnąć jakąś funkcję za pomocą polecenia Python, możesz użyć "co" (copilot, w skrócie `,`). Na przykład `x python , Jak uruchomić serwer HTTP udostępniający całą zawartość katalogu $HOME` zwróci `python -m http.server --directory "$HOME"`.



Jeśli potrzebujesz sprawdzić odpowiedni kod, możesz użyć "coco" (code copilot, w skrócie `,,`):


1. `x python ,, Włóż nazwy plików z katalogu $HOME do slownika`.
2. Użyjemy lokalnego interpretera Pythona do lintingu i sprawdzenia poprawności składni. Jeśli pojawią się jakiekolwiek problemy, użytkownik może zapakować problem i kod, aby wrócić do GPT z ponownym pytaniem.

## Użycie

```sh
x python <#1> <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Skrypt python |
| `#n` | Rozszerza podpolecenia lub opcje `python` |
