---
url: /pl/mod/env/var.md
---
# x env var

Utwórz kopię zapasową lub przywróć środowisko

## Przykłady

Przywróć zmienną środowiskową HELLO z kopii zapasowej

```sh
x env var recover HELLO
```

Przywróć środowisko zapisane przez wszystkie zmienne

```sh
x env var recoverall
```

Zapisz PATH bieżącego node i java w zmiennych np i jp; Wykonaj kopię środowiska node

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

Przywróć środowisko zapisane w zmiennych np i jp

```sh
x env var recover np jp
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | Kopia zapasowa zmiennych środowiskowych |
| [x env var get_backup](#x-env-var-get-backup) | Podgląd wartości zapisanych zmiennych środowiskowych |


### x env var backup

Kopia zapasowa zmiennych środowiskowych


- **Użycie**:

```sh
x env var backup
```

### x env var get_backup

Podgląd wartości zapisanych zmiennych środowiskowych


- **Użycie**:

```sh
x env var get_backup
```