---
url: /de/mod/gl/group.md
---
# x gl group

Gruppenverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | Alle Gruppen auflisten |
| [x gl group info](#x-gl-group-info) | Gruppeninformationen anzeigen |
| [x gl group create](#x-gl-group-create) | Gruppe erstellen |
| [x gl group edit](#x-gl-group-edit) | Gruppe aktualisieren |
| [x gl group rm](#x-gl-group-rm) | Gruppe entfernen |
| [x gl group member](#x-gl-group-member) | Verwaltung der Gruppenmitglieder |
| [x gl group repo](#x-gl-group-repo) | Verwaltung der Gruppen-Repositories |
| [x gl group mr](#x-gl-group-mr) | Gruppen-Merge-Requests auflisten |
| [x gl group variable](#x-gl-group-variable) | Verwaltung der Gruppenvariablen |


### x gl group ls

Alle Gruppen auflisten


- **Verwendung**:

```sh
x gl group ls
```

### x gl group info

Gruppeninformationen anzeigen


- **Verwendung**:

```sh
x gl group info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;group_path&gt; oder .id=&lt;group_id&gt; |


### x gl group create

Gruppe erstellen


- **Verwendung**:

```sh
x gl group create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Gruppe |


### x gl group edit

Gruppe aktualisieren


- **Verwendung**:

```sh
x gl group edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;group_path&gt; oder .id=&lt;group_id&gt; |


### x gl group rm

Gruppe entfernen


- **Verwendung**:

```sh
x gl group rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;group_path&gt; oder .id=&lt;group_id&gt; |


### x gl group member

Verwaltung der Gruppenmitglieder


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | Gruppenmitglieder auflisten |
| [x gl group member info](#x-gl-group-member-info) | Informationen zum Benutzer als Gruppenmitglied anzeigen |
| [x gl group member add](#x-gl-group-member-add) | Gruppenmitglied hinzufügen |
| [x gl group member edit](#x-gl-group-member-edit) | Gruppenmitglied aktualisieren |
| [x gl group member rm](#x-gl-group-member-rm) | Gruppenmitglied entfernen |


### x gl group member ls

Gruppenmitglieder auflisten


- **Verwendung**:

```sh
x gl group member ls
```

### x gl group member info

Informationen zum Benutzer als Gruppenmitglied anzeigen


- **Verwendung**:

```sh
x gl group member info <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

Gruppenmitglied hinzufügen


- **Verwendung**:

```sh
x gl group member add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

Gruppenmitglied aktualisieren


- **Verwendung**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

Gruppenmitglied entfernen


- **Verwendung**:

```sh
x gl group member rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

Verwaltung der Gruppen-Repositories


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | Alle Gruppen auflisten |


### x gl group repo ls

Alle Gruppen auflisten


- **Verwendung**:

```sh
x gl group repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID oder der Gruppenpfad |


### x gl group mr

Gruppen-Merge-Requests auflisten


- **Verwendung**:

```sh
x gl group mr
```

### x gl group variable

Verwaltung der Gruppenvariablen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | Gruppenvariablen auflisten |
| [x gl group variable info](#x-gl-group-variable-info) | Informationen zur Gruppenvariablen anzeigen |
| [x gl group variable create](#x-gl-group-variable-create) | Gruppenvariable erstellen |
| [x gl group variable edit](#x-gl-group-variable-edit) | Gruppenvariable aktualisieren |
| [x gl group variable rm](#x-gl-group-variable-rm) | Gruppenvariable entfernen |


### x gl group variable ls

Gruppenvariablen auflisten


- **Verwendung**:

```sh
x gl group variable ls
```

### x gl group variable info

Informationen zur Gruppenvariablen anzeigen


- **Verwendung**:

```sh
x gl group variable info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Schlüssel einer Variablen |


### x gl group variable create

Gruppenvariable erstellen


- **Verwendung**:

```sh
x gl group variable create
```

### x gl group variable edit

Gruppenvariable aktualisieren


- **Verwendung**:

```sh
x gl group variable edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Schlüssel einer Variablen |


### x gl group variable rm

Gruppenvariable entfernen


- **Verwendung**:

```sh
x gl group variable rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Schlüssel einer Variablen |
