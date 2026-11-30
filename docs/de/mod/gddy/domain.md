---
url: /de/mod/gddy/domain.md
---
# x gddy domain

Domainverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | Shopper-ID, dessen Domains abgerufen werden sollen |
| [x gddy domain available](#x-gddy-domain-available) | Ermitteln, ob die angegebene Domain verfügbar ist (das Konto benötigt mindestens 20 Domains, um diese API zu nutzen) |
| [x gddy domain info](#x-gddy-domain-info) | Details zum angegebenen Domain abrufen |
| [x gddy domain record](#x-gddy-domain-record) | DNS-Record-Verwaltung |


### x gddy domain ls

Shopper-ID, dessen Domains abgerufen werden sollen


- **Verwendung**:

```sh
x gddy domain ls
```

### x gddy domain available

Ermitteln, ob die angegebene Domain verfügbar ist (das Konto benötigt mindestens 20 Domains, um diese API zu nutzen)


- **Verwendung**:

```sh
x gddy domain available <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domainname, dessen Verfügbarkeit geprüft werden soll |


### x gddy domain info

Details zum angegebenen Domain abrufen


- **Verwendung**:

```sh
x gddy domain info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domainname, dessen Details abgerufen werden sollen |


### x gddy domain record

DNS-Record-Verwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | Die angegebenen DNS Records zum angegebenen Domain hinzufügen |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | DNS Records für das angegebene Domain über eine interaktive Oberfläche abrufen |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | DNS Records für das angegebene Domain als Terminaltabelle abrufen |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | Das angegebene Domain mit dem angegebenen Typ und Namen bearbeiten |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | Alle DNS Records des angegebenen Domains mit dem angegebenen Typ und Namen löschen |


### x gddy domain record add

Die angegebenen DNS Records zum angegebenen Domain hinzufügen


- **Verwendung**:

```sh
x gddy domain record add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domain, dessen DNS Records ergänzt werden sollen |


### x gddy domain record ls

DNS Records für das angegebene Domain über eine interaktive Oberfläche abrufen


- **Verwendung**:

```sh
x gddy domain record ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domain, dessen DNS Records abgerufen werden sollen |


### x gddy domain record ll

DNS Records für das angegebene Domain als Terminaltabelle abrufen


- **Verwendung**:

```sh
x gddy domain record ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domain, dessen DNS Records abgerufen werden sollen |


### x gddy domain record edit

Das angegebene Domain mit dem angegebenen Typ und Namen bearbeiten


- **Verwendung**:

```sh
x gddy domain record edit <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domain, dessen DNS Records bearbeitet werden sollen |


### x gddy domain record rm

Alle DNS Records des angegebenen Domains mit dem angegebenen Typ und Namen löschen


- **Verwendung**:

```sh
x gddy domain record rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Domain, dessen DNS Records gelöscht werden sollen |
