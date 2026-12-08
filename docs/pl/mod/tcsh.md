---
url: /pl/mod/tcsh.md
---
# x tcsh

tcsh jest w istocie powłoką C z programowalnym uzupełnianiem wiersza poleceń, edycją wiersza poleceń i kilkoma innymi funkcjami.

Ten moduł przede wszystkim zapewnia obsługę wywoływania zestawu narzędzi x-cmd w tcsh; a także dodaje funkcje takie jak czatowanie z @gpt i ChatGPT oraz generowanie poleceń tcsh za pomocą LLM.

## Przykłady

Zmodyfikuj plik $HOME/.tcshrc, aby wprowadzić zestaw narzędzi x-cmd (w tym polecenie x, polecenie c, @gpt, polecenie przecinek itd.) do środowiska tcsh.

```sh
x tcsh setup
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | Wstrzyknij x-cmd do środowiska tcsh |


### x tcsh setup

Wstrzyknij x-cmd do środowiska tcsh


- **Użycie**:

```sh
x tcsh setup|--setup
```