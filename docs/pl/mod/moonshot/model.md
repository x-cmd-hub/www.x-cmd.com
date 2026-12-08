---
url: /pl/mod/moonshot/model.md
---
# x moonshot model

Przeglądanie i zarządzanie modelami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x moonshot model ls](#x-moonshot-model-ls) | Wypisz wszystkie modele |
| [x moonshot model set](#x-moonshot-model-set) | Ustaw model |
| [x moonshot model get](#x-moonshot-model-get) | Pobierz bieżący model |


### x moonshot model ls

Wypisz wszystkie modele


- **Użycie**:

```sh
x moonshot model ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Format wyjścia<br>`-j|--json` &#124; `-y|--yml` &#124; `--csv` &#124; `--app` |


### x moonshot model set

Ustaw model


- **Użycie**:

```sh
x moonshot model set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | model<br>`kimi-latest` &#124; `moonshot-v1-8k` &#124; `moonshot-v1-32k` &#124; `moonshot-v1-128k` |


### x moonshot model get

Pobierz bieżący model


- **Użycie**:

```sh
x moonshot model get
```