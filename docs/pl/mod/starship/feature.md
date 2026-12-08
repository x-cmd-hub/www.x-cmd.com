---
url: /pl/mod/starship/feature.md
---
# x starship feature

Zarządzaj funkcjami bieżącego motywu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | Ustaw globalną funkcję motywu. Jeśli nie określono środowiska terminala, zmieniona zostanie wartość domyślnego środowiska terminala. |
| [x starship feature cat](#x-starship-feature-cat) | Wyświetl globalny plik konfiguracji funkcji |
| [x starship feature get](#x-starship-feature-get) | Pobierz wartość wskazanej funkcji w bieżącym środowisku |


### x starship feature use

Ustaw globalną funkcję motywu. Jeśli nie określono środowiska terminala, zmieniona zostanie wartość domyślnego środowiska terminala.


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

Wczytaj domyślne wtyczki zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Użycie**:

```sh
x starship feature use zshplugin <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Strategia<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

Wyświetl globalny plik konfiguracji funkcji


- **Użycie**:

```sh
x starship feature cat
```

### x starship feature get

Pobierz wartość wskazanej funkcji w bieżącym środowisku


- **Użycie**:

```sh
x starship feature get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | funkcja<br>`zshplugin` |
