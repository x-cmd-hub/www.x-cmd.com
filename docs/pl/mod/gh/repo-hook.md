---
url: /pl/mod/gh/repo-hook.md
---
# x gh repo hook

zarządzanie webhookami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | wypisz webhooki repozytorium |
| [x gh repo hook create](#x-gh-repo-hook-create) | utwórz webhook repozytorium |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | edytuj konfigurację webhooka repozytorium |
| [x gh repo hook info](#x-gh-repo-hook-info) | pokaż szczegółowe informacje o webhooku repozytorium |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | usuń webhook repozytorium |


### x gh repo hook ls

wypisz webhooki repozytorium


- **Użycie**:

```sh
x gh repo hook ls
```

### x gh repo hook create

utwórz webhook repozytorium



::: tip
zdarzenia: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Użycie**:

```sh
x gh repo hook create
```

### x gh repo hook edit

edytuj konfigurację webhooka repozytorium



::: tip
zdarzenia: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Użycie**:

```sh
x gh repo hook edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gh repo hook ls`) |


### x gh repo hook info

pokaż szczegółowe informacje o webhooku repozytorium


- **Użycie**:

```sh
x gh repo hook info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gh repo hook ls`) |


### x gh repo hook rm

usuń webhook repozytorium


- **Użycie**:

```sh
x gh repo hook rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gh repo hook ls`) |
