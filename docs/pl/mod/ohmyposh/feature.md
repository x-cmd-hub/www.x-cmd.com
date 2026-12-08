---
url: /pl/mod/ohmyposh/feature.md
---
# x ohmyposh feature

Zarządzaj funkcjami bieżącego motywu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | Ustaw globalną funkcję motywu. Jeśli nie określono środowiska terminala, zmieniona zostanie wartość domyślnego środowiska terminala. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | Wyświetl globalny plik konfiguracyjny funkcji |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | Pobierz wartość wskazanej funkcji w bieżącym środowisku |


### x ohmyposh feature use

Ustaw globalną funkcję motywu. Jeśli nie określono środowiska terminala, zmieniona zostanie wartość domyślnego środowiska terminala.


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Użycie**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

Wyświetl globalny plik konfiguracyjny funkcji


- **Użycie**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

Pobierz wartość wskazanej funkcji w bieżącym środowisku


- **Użycie**:

```sh
x ohmyposh feature get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
