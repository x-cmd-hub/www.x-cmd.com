---
url: /de/mod/feishu/group.md
---
# x feishu group

Feishu-Gruppen auflisten, Gruppeninformationen und Mitglieder abrufen

## Beispiele

Feishu-Gruppen auflisten

```sh
x feishu group ls
```

Informationen der angegebenen Gruppe abrufen

```sh
x feishu group info --chatid <chat_id>
```

Gruppen im JSON-Format auflisten

```sh
x feishu group ls --json
```

Mitglieder der angegebenen Gruppe auflisten

```sh
x feishu group member ls --chatid <chat_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | Feishu-Gruppen auflisten |
| [x feishu group info](#x-feishu-group-info) | Grundinformationen der angegebenen Gruppe abrufen |
| [x feishu group member](#x-feishu-group-member) | Mitglieder der angegebenen Gruppe auflisten |


### x feishu group ls

Feishu-Gruppen auflisten


- **Beispiele**:

Alle Feishu-Gruppen auflisten

```sh
x feishu group ls
```

Gruppen im JSON-Format auflisten

```sh
x feishu group ls --json
```

Nach Erstellungszeit aufsteigend sortieren

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **Verwendung**:

```sh
x feishu group ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--sort` &lt;type&gt; | Sortiertyp |
| `--page` &lt;size&gt; | Seitengröße |
| `--json` | Im JSON-Format ausgeben |


### x feishu group info

Grundinformationen der angegebenen Gruppe abrufen


- **Beispiele**:

Informationen der angegebenen Gruppe abrufen

```sh
x feishu group info --chatid <chat_id>
```

Gruppeninformationen im JSON-Format abrufen

```sh
x feishu group info --chatid <chat_id> --json
```

- **Verwendung**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Gruppen-chat_id (kann über `x feishu group ls` bezogen werden) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Im JSON-Format ausgeben |


### x feishu group member

Mitglieder der angegebenen Gruppe auflisten


- **Beispiele**:

Mitglieder der angegebenen Gruppe auflisten

```sh
x feishu group member ls --chatid <chat_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | Mitglieder der angegebenen Gruppe auflisten |


### x feishu group member ls

Mitglieder der angegebenen Gruppe auflisten


- **Beispiele**:

Mitglieder der angegebenen Gruppen-chat_id auflisten

```sh
x feishu group member ls --chatid <chat_id>
```

Gruppenmitglieder im JSON-Format auflisten

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **Verwendung**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Gruppen-chat_id (kann über `x feishu group ls` bezogen werden) |
| `--page` &lt;size&gt; |  | Seitengröße (max. 100) |
| `--id-type` &lt;type&gt; |  | Typ der Mitglieder-ID (open_id / union_id / user_id, Standard open_id) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Im JSON-Format ausgeben |
