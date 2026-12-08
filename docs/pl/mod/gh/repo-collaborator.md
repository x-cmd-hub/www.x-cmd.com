---
url: /pl/mod/gh/repo-collaborator.md
---
# x gh repo collaborator

zarządzanie współpracownikami repozytorium

## Przykłady

wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

dodaj &lt;user&gt; jako współpracownika do &lt;org&gt;/&lt;repo&gt;. A uprawnienie to zapis

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | Interaktywny UI pokazuje współpracowników repozytorium |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | wypisz współpracowników repozytorium |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | dodaj współpracownika do repozytorium |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | Zmień rolę współpracownika repozytorium |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | usuń współpracownika z repozytorium |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | zarządzanie zaproszeniami repozytorium |


### x gh repo collaborator ls

Interaktywny UI pokazuje współpracowników repozytorium


- **Użycie**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

wypisz współpracowników repozytorium


- **Przykłady**:

wypisz współpracowników repozytoriów bieżącego użytkownika

```sh
x gh repo collaborator ll --repo <repo>
```

wypisz i pokaż współpracowników repozytorium organizacji &lt;org_path&gt;/&lt;repo&gt;

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **Użycie**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

dodaj współpracownika do repozytorium


- **Przykłady**:

dodaj &lt;user&gt; jako współpracownika do &lt;org&gt;/&lt;repo&gt;. A uprawnienie to zapis

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` | ścieżka logowania użytkownika |


### x gh repo collaborator edit

Zmień rolę współpracownika repozytorium


- **Przykłady**:

Zmień uprawnienie &lt;user&gt; do zapisu w &lt;org&gt;/&lt;repo&gt;

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


### x gh repo collaborator rm

usuń współpracownika z repozytorium


- **Użycie**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` | ścieżka logowania użytkownika |


### x gh repo collaborator invitation

zarządzanie zaproszeniami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | wypisz zaproszenia dla repozytorium lub bieżącego użytkownika |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | Zmień uprawnienie zaproszenia w repozytorium |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | przyjmij zaproszenie dla użytkownika |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | odrzucić zaproszenie dla użytkownika |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | anuluj zaproszenie wysłane przez repozytorium |


### x gh repo collaborator invitation ls

wypisz zaproszenia dla repozytorium lub bieżącego użytkownika


- **Użycie**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

Zmień uprawnienie zaproszenia w repozytorium


- **Użycie**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID zaproszenia (uzyskaj przez `x gh repo collaborator invitation ls`) |


### x gh repo collaborator invitation accept

przyjmij zaproszenie dla użytkownika


- **Użycie**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID zaproszenia (uzyskaj przez `x gh repo collaborator invitation ls`) |
| `#n` | ID zaproszenia |


### x gh repo collaborator invitation rm

odrzucić zaproszenie dla użytkownika


- **Użycie**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID zaproszenia (uzyskaj przez `x gh repo collaborator invitation ls`) |
| `#n` | ID zaproszenia |


### x gh repo collaborator invitation cancel

anuluj zaproszenie wysłane przez repozytorium


- **Użycie**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID zaproszenia (uzyskaj przez `x gh repo collaborator invitation ls`) |
| `#n` | ID zaproszenia |
