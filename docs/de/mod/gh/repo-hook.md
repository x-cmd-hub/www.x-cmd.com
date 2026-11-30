---
url: /de/mod/gh/repo-hook.md
---
# x gh repo hook

Verwaltung der Repo-Webhooks

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | Repo-Webhooks auflisten |
| [x gh repo hook create](#x-gh-repo-hook-create) | Repo-Webhook erstellen |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | Konfiguration des Repo-Webhooks bearbeiten |
| [x gh repo hook info](#x-gh-repo-hook-info) | Detailinformationen zum Repo-Webhook anzeigen |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | Repo-Webhook entfernen |


### x gh repo hook ls

Repo-Webhooks auflisten


- **Verwendung**:

```sh
x gh repo hook ls
```

### x gh repo hook create

Repo-Webhook erstellen



::: tip
Ereignisse: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Verwendung**:

```sh
x gh repo hook create
```

### x gh repo hook edit

Konfiguration des Repo-Webhooks bearbeiten



::: tip
Ereignisse: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Verwendung**:

```sh
x gh repo hook edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gh repo hook ls` ermitteln) |


### x gh repo hook info

Detailinformationen zum Repo-Webhook anzeigen


- **Verwendung**:

```sh
x gh repo hook info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gh repo hook ls` ermitteln) |


### x gh repo hook rm

Repo-Webhook entfernen


- **Verwendung**:

```sh
x gh repo hook rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gh repo hook ls` ermitteln) |
