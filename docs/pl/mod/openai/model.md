---
url: /pl/mod/openai/model.md
---
# x openai model

Pobierz informacje o modelu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x openai model ls](#x-openai-model-ls) | Wypisz wszystkie modele |
| [x openai model ll](#x-openai-model-ll) | Pobierz szczegółowe informacje o modelu |
| [x openai model set](#x-openai-model-set) | Ustaw model domyślny |
| [x openai model get](#x-openai-model-get) | Pobierz aktualnie aktywny model |


### x openai model ls

Wypisz wszystkie modele


- **Użycie**:

```sh
x openai model ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Format wyjścia<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x openai model ll

Pobierz szczegółowe informacje o modelu


- **Użycie**:

```sh
x openai model ll
```

### x openai model set

Ustaw model domyślny


- **Użycie**:

```sh
x openai model set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Model do ustawienia |


### x openai model get

Pobierz aktualnie aktywny model


- **Użycie**:

```sh
x openai model get
```