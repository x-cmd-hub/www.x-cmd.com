---
url: /pl/mod/git/part.md
---
# x git part

zarządzanie częściowymi repozytoriami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | Sporadycznie sklonuj repozytorium git. Uwzględnij tylko pliki najwyższego poziomu |
| [x git part ls](#x-git-part-ls) | skrót dla `git ls-tree`. wypisz zawartość obiektu drzewa |
| [x git part set](#x-git-part-set) | skrót dla `x git part checkout set`. Wskaż pliki i katalogi do częściowego checkoutu |
| [x git part add](#x-git-part-add) | skrót dla `x git part checkout add`. Dodaj pliki lub foldery do częściowego checkoutu |
| [x git part checkout](#x-git-part-checkout) | zarządzanie częściowym checkoutem. nakładka na 'git sparse-checkout' |


### x git part cl

Sporadycznie sklonuj repozytorium git. Uwzględnij tylko pliki najwyższego poziomu


- **Użycie**:

```sh
x git part cl|clone <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | URL zdalnego repozytorium |


### x git part ls

skrót dla `git ls-tree`. wypisz zawartość obiektu drzewa


- **Użycie**:

```sh
x git part ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | określ referencję. domyślnie HEAD |


### x git part set

skrót dla `x git part checkout set`. Wskaż pliki i katalogi do częściowego checkoutu


- **Użycie**:

```sh
x git part set <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | plik lub katalog |


### x git part add

skrót dla `x git part checkout add`. Dodaj pliki lub foldery do częściowego checkoutu


- **Użycie**:

```sh
x git part add <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | plik lub katalog |


### x git part checkout

zarządzanie częściowym checkoutem. nakładka na 'git sparse-checkout'


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | Zainicjuj częściowy checkout |
| [x git part checkout ls](#x-git-part-checkout-ls) | wypisz pliki lub foldery częściowego checkoutu |
| [x git part checkout set](#x-git-part-checkout-set) | Skonfiguruj pliki i katalogi dla częściowego checkoutu |
| [x git part checkout add](#x-git-part-checkout-add) | Dodaj pliki lub foldery do częściowego checkoutu |
| [x git part checkout disable](#x-git-part-checkout-disable) | Wyłącz tryb częściowego checkoutu. Powrót do trybu pełnego repozytorium |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | ponownie zastosuj tryb częściowego checkoutu |


### x git part checkout init

Zainicjuj częściowy checkout


- **Użycie**:

```sh
x git part checkout|co init
```

### x git part checkout ls

wypisz pliki lub foldery częściowego checkoutu


- **Użycie**:

```sh
x git part checkout|co ls
```

### x git part checkout set

Skonfiguruj pliki i katalogi dla częściowego checkoutu


- **Użycie**:

```sh
x git part checkout|co set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pliku lub katalogu. [ domyślnie wszystkie pliki i katalogi ] |


### x git part checkout add

Dodaj pliki lub foldery do częściowego checkoutu


- **Użycie**:

```sh
x git part checkout|co add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | plik lub katalog |


### x git part checkout disable

Wyłącz tryb częściowego checkoutu. Powrót do trybu pełnego repozytorium


- **Użycie**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

ponownie zastosuj tryb częściowego checkoutu


- **Użycie**:

```sh
x git part checkout|co reapply
```