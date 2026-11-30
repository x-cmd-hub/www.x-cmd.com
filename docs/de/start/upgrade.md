---
url: /de/start/upgrade.md
---

# Upgrade auf die neueste Version

## Schnellstart

```bash
x upgrade
```

Oder führe das Installationsskript erneut aus:

```bash
eval "$(curl https://get.x-cmd.com)"
```

## Erklärung

Wir veröffentlichen nur Versionen, die unsere internen, strengen Tests bestanden haben. `latest` zeigt immer auf die neueste stabile Version, und das Installationsskript lädt automatisch die neueste Version herunter und aktualisiert sie.

**Upgrade-Methoden:**

::::ol
:::li Über das Installationsskript
`eval "$(curl https://get.x-cmd.com)"` — dieses Skript unterstützt sowohl die Erstinstallation als auch Upgrades.
:::
:::li Über den Befehl `x upgrade`
Dieser Befehl prüft zuerst, ob eine neue Version vorliegt, und führt in dem Fall Methode 1 aus.
:::
::::

## Das Upgrade wirkt sich nicht auf offene Shells aus

Damit offene Shells stabil bleiben und POSIX-Shell-Skripte zuverlässig laufen, löscht der Upgrade-Prozess den vorhandenen x-cmd-Code nicht. Shell-Umgebungen, die eine ältere Version geladen haben, sind von der neuen Version nicht betroffen.

::::ol
:::li Beispiel-Szenario
1. Du hast eine offene Shell (Shell-A), die die von `latest` gezeigte Version geladen hat (z. B. v0.1.15)
2. Du führst ein Upgrade durch, und `latest` zeigt jetzt auf v0.2.0
3. Nach dem Upgrade:
   - Shell-A verwendet weiterhin x-cmd v0.1.15
   - Neu geöffnete Shells verwenden x-cmd v0.2.0
:::
:::li Wie wird die Shell behandelt, die den Upgrade-Befehl ausgeführt hat?
1. Wenn die Shell, die den Upgrade-Befehl ausgeführt hat, x-cmd noch nicht geladen hatte, lädt sie nach dem Upgrade die neueste Version
2. Wenn die Shell, die den Upgrade-Befehl ausgeführt hat, x-cmd bereits geladen hatte, lädt sie nach dem Upgrade nicht sofort die neueste Version. Das System startet in dieser Shell eine neue Shell und lädt dort die neueste x-cmd-Version
:::
::::

## [x-cmd-Laufzeitmodus](/de/start/shell.md)

### x-cmd als POSIX-Shell-Bibliothek

Für POSIX Shell ist x-cmd eine Bibliothek und kein externes Skript oder Kommando. Ein Hot-Plugging ist deshalb sehr schwierig.

Hot-Plugging wurde versucht, aber wegen der häufigen Änderungen an Umgebungsvariablen (Nutzer ändern beim Arbeiten in der Shell ebenfalls Umgebungsvariablen) und wegen des Anspruchs, den effizienten Betrieb sowie die Einfachheit und Wartbarkeit des Codes von x-cmd zu erhalten, wurde dieses Design schließlich verworfen. Das Design vermeidet daher, in einer Shell mehrere Versionen von x-cmd zu laden, **und stellt sicher, dass sie nur einmal geladen wird**.

### Für Nushell, Elvish, Tcsh, Xonsh, Powershell

Für diese Shells ist x-cmd eher ein externes Kommando; derzeit gibt es in offenen Nicht-POSIX-Shells keine Sperre der x-cmd-Version.

Künftig ist geplant, die x-cmd-Version auch in Nicht-POSIX-Shell-Umgebungen zu sperren, um die Stabilität der Umgebung zu verbessern.
