---
url: /de/mod/docker/fz.md
---
# x docker fz

Interaktive Docker-Verwaltungsoberfläche auf Basis von fzf, die schnellen Zugriff auf Container und Images ermöglicht


::: tip
- ctrl-w: Zeilenumbruch der Vorschau umschalten
- ctrl-r: Vorscha Größe ändern oder ausblenden
- ctrl-s/tab: Ansicht wechseln (Images/Container)
- enter: Aktionsmenü öffnen
:::


## Beispiele

Eine interaktive Oberfläche öffnen, um laufende Container zu durchsuchen und zu verwalten

```sh
x docker fz
```

Eine interaktive Oberfläche öffnen, um lokale Images anzuzeigen und Aktionen wie Entfernen oder Ausführen durchzuführen

```sh
x docker fz img
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen |
| [x docker fz ps](#x-docker-fz-ps) | Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus |


### x docker fz img

Durchsucht und wählt lokal verfügbare Docker-Images interaktiv für Aktionen wie Ausführen oder Entfernen


- **Verwendung**:

```sh
x docker fz img
```

### x docker fz ps

Listet laufende Container interaktiv auf und führt häufige Aktionen wie Exec, Stop oder Inspect aus


- **Verwendung**:

```sh
x docker fz ps
```