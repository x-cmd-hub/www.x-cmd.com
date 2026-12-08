---
url: /pl/mod/gh/secret.md
---
# x gh secret

zarządzanie GitHub Secrets

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | Lista sekretów |
| [x gh secret set](#x-gh-secret-set) | Tworzenie lub aktualizacja sekretów |
| [x gh secret rm](#x-gh-secret-rm) | Usuń sekrety |


### x gh secret ls

Lista sekretów


- **Przykłady**:

Lista sekretów organizacji x-cmd

```sh
x gh secret ls --org x-cmd
```

- **Użycie**:

```sh
x gh secret ls
```

### x gh secret set

Tworzenie lub aktualizacja sekretów


- **Przykłady**:

Twórz lub aktualizuj sekrety action organizacji &lt;org_name&gt;

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

Twórz lub aktualizuj sekrety action repozytorium &lt;owner/repo&gt;

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

Ustaw wiele sekretów zaimportowanych z pliku ".env" jako sekrety action repozytorium &lt;owner/repo&gt;

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **Użycie**:

```sh
x gh secret set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Sekrety docelowe. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

Usuń sekrety


- **Użycie**:

```sh
x gh secret rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwy sekretów |
