---
url: /de/mod/gh/repo-collaborator.md
---
# x gh repo collaborator

Verwaltung der Repo-Mitwirkenden

## Beispiele

Mitwirkende des Repos &lt;owner&gt;/&lt;repo&gt; auflisten

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

&lt;user&gt; als Mitwirkenden zu &lt;org&gt;/&lt;repo&gt; hinzufügen, mit Push-Berechtigung

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | Interaktive UI zeigt Repo-Mitwirkende |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | Repo-Mitwirkende auflisten |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | Repo-Mitwirkenden hinzufügen |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | Rolle der Repo-Mitwirkenden ändern |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | Repo-Mitwirkenden entfernen |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | Verwaltung der Repo-Einladungen |


### x gh repo collaborator ls

Interaktive UI zeigt Repo-Mitwirkende


- **Verwendung**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

Repo-Mitwirkende auflisten


- **Beispiele**:

Mitwirkende der Repositories des aktuellen Benutzers auflisten

```sh
x gh repo collaborator ll --repo <repo>
```

Mitwirkende des Organisations-Repos &lt;org_path&gt;/&lt;repo&gt; anzeigen

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **Verwendung**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

Repo-Mitwirkenden hinzufügen


- **Beispiele**:

&lt;user&gt; als Mitwirkenden zu &lt;org&gt;/&lt;repo&gt; hinzufügen, mit Push-Berechtigung

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |
| `#n` | Anmeldepfad des Benutzers |


### x gh repo collaborator edit

Rolle der Repo-Mitwirkenden ändern


- **Beispiele**:

Push-Berechtigung des Mitwirkenden &lt;user&gt; in &lt;org&gt;/&lt;repo&gt; ändern

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |


### x gh repo collaborator rm

Repo-Mitwirkenden entfernen


- **Verwendung**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |
| `#n` | Anmeldepfad des Benutzers |


### x gh repo collaborator invitation

Verwaltung der Repo-Einladungen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | Einladungen für das Repo oder den aktuellen Benutzer auflisten |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | Berechtigung der Repository-Einladung ändern |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | Einladung für den Benutzer annehmen |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | Einladung für den Benutzer ablehnen |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | Die vom Repository gesendete Einladung stornieren |


### x gh repo collaborator invitation ls

Einladungen für das Repo oder den aktuellen Benutzer auflisten


- **Verwendung**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

Berechtigung der Repository-Einladung ändern


- **Verwendung**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Einladungs-ID (über `x gh repo collaborator invitation ls` ermitteln) |


### x gh repo collaborator invitation accept

Einladung für den Benutzer annehmen


- **Verwendung**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Einladungs-ID (über `x gh repo collaborator invitation ls` ermitteln) |
| `#n` | Einladungs-ID |


### x gh repo collaborator invitation rm

Einladung für den Benutzer ablehnen


- **Verwendung**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Einladungs-ID (über `x gh repo collaborator invitation ls` ermitteln) |
| `#n` | Einladungs-ID |


### x gh repo collaborator invitation cancel

Die vom Repository gesendete Einladung stornieren


- **Verwendung**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Einladungs-ID (über `x gh repo collaborator invitation ls` ermitteln) |
| `#n` | Einladungs-ID |
