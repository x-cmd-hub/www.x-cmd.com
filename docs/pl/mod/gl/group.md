---
url: /pl/mod/gl/group.md
---
# x gl group

Zarządzanie grupami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | wypisz wszystkie grupy |
| [x gl group info](#x-gl-group-info) | pokaż informacje o grupie |
| [x gl group create](#x-gl-group-create) | utwórz grupę |
| [x gl group edit](#x-gl-group-edit) | Zaktualizuj grupę |
| [x gl group rm](#x-gl-group-rm) | usuń grupę |
| [x gl group member](#x-gl-group-member) | zarządzanie członkami grupy |
| [x gl group repo](#x-gl-group-repo) | zarządzanie repozytoriami grupy |
| [x gl group mr](#x-gl-group-mr) | wypisz merge requesty grupy |
| [x gl group variable](#x-gl-group-variable) | zarządzanie zmiennymi grupy |


### x gl group ls

wypisz wszystkie grupy


- **Użycie**:

```sh
x gl group ls
```

### x gl group info

pokaż informacje o grupie


- **Użycie**:

```sh
x gl group info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;group_path&gt; lub .id=&lt;group_id&gt; |


### x gl group create

utwórz grupę


- **Użycie**:

```sh
x gl group create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa grupy |


### x gl group edit

Zaktualizuj grupę


- **Użycie**:

```sh
x gl group edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;group_path&gt; lub .id=&lt;group_id&gt; |


### x gl group rm

usuń grupę


- **Użycie**:

```sh
x gl group rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;group_path&gt; lub .id=&lt;group_id&gt; |


### x gl group member

zarządzanie członkami grupy


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | wypisz członków grupy |
| [x gl group member info](#x-gl-group-member-info) | pokaż informacje o użytkowniku jako członku grupy |
| [x gl group member add](#x-gl-group-member-add) | dodaj członka grupy |
| [x gl group member edit](#x-gl-group-member-edit) | Zaktualizuj członka grupy |
| [x gl group member rm](#x-gl-group-member-rm) | usuń członka grupy |


### x gl group member ls

wypisz członków grupy


- **Użycie**:

```sh
x gl group member ls
```

### x gl group member info

pokaż informacje o użytkowniku jako członku grupy


- **Użycie**:

```sh
x gl group member info <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

dodaj członka grupy


- **Użycie**:

```sh
x gl group member add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

Zaktualizuj członka grupy


- **Użycie**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

usuń członka grupy


- **Użycie**:

```sh
x gl group member rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

zarządzanie repozytoriami grupy


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | wypisz wszystkie grupy |


### x gl group repo ls

wypisz wszystkie grupy


- **Użycie**:

```sh
x gl group repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator lub ścieżka grupy |


### x gl group mr

wypisz merge requesty grupy


- **Użycie**:

```sh
x gl group mr
```

### x gl group variable

zarządzanie zmiennymi grupy


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | wypisz zmienne grupy |
| [x gl group variable info](#x-gl-group-variable-info) | pokaż informacje o zmiennych grupy |
| [x gl group variable create](#x-gl-group-variable-create) | utwórz zmienną grupy |
| [x gl group variable edit](#x-gl-group-variable-edit) | Zaktualizuj zmienną grupy |
| [x gl group variable rm](#x-gl-group-variable-rm) | usuń zmienną grupy |


### x gl group variable ls

wypisz zmienne grupy


- **Użycie**:

```sh
x gl group variable ls
```

### x gl group variable info

pokaż informacje o zmiennych grupy


- **Użycie**:

```sh
x gl group variable info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz zmiennej |


### x gl group variable create

utwórz zmienną grupy


- **Użycie**:

```sh
x gl group variable create
```

### x gl group variable edit

Zaktualizuj zmienną grupy


- **Użycie**:

```sh
x gl group variable edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz zmiennej |


### x gl group variable rm

usuń zmienną grupy


- **Użycie**:

```sh
x gl group variable rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz zmiennej |
