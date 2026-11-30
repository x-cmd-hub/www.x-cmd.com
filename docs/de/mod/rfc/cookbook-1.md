---
url: /de/mod/rfc/cookbook-1.md
---

# RFC-Abfrage auf der Kommandozeile mit interaktiver Vorschau

## Interaktive Vorschau von RFC-Dokumenten

**RFC-Dokumente (Request for Comments)** sind die maßgebliche Sammlung von Internetstandards und etablierten Praktiken und decken verschiedene Netzwerkprotokolle, Systemarchitekturen, bewährte Vorgehensweisen und mehr ab. Mit `x rfc` kannst du diese Dokumente schnell durchsuchen und nachschlagen, ohne sie manuell herunterzuladen oder zu suchen.

Führe einfach den folgenden Befehl aus, um die interaktive APP zu öffnen und grundlegende Informationen zu RFC-Dokumenten schnell anzusehen:

```sh
x rfc
```

![x rfc](/de/image/mod/rfc.1_1.webp)

In der interaktiven APP:

::::ul
:::li Linke Tabelle
Durchsuche die IDs und Titel der RFC-Dokumente, um schnell das gesuchte Dokument zu finden
:::

:::li Rechtes Vorschaufenster
Zeigt die wichtigsten Informationen zum Dokument an, etwa Autor, Veröffentlichungsdatum, verwandte RFC-Verweise und mehr
:::

:::li Nächste Schritte
Nachdem du ein Dokument ausgewählt und die Eingabetaste gedrückt hast, kannst du den vollständigen Inhalt im geteilten Bildschirm ansehen
:::
::::

## Bestimmte RFC-Dokumente ansehen

Wenn du die Nummer des RFC-Dokuments schon kennst, kannst du direkt den vollständigen Inhalt ansehen. Um zum Beispiel `RFC 1003` zu sehen:

```sh
x rfc 1003
```

![x rfc 1003](/de/image/mod/rfc.1_2.webp)

Damit wird direkt das RFC-1003-Dokument geöffnet, sodass du die relevanten technischen Spezifikationen oder Standardbeschreibungen schnell bekommst.

## Online-Suche nach RFC-Dokumenten

Wenn du die Nummer des RFC-Dokuments nicht sicher bist und Inhalte zu einem bestimmten Thema finden möchtest, kannst du `x rfc :` für die Online-Suche verwenden.

Dieser Befehl entspricht `x rfc ddgo` (Kurzform für die DuckDuckGo-Suche), das passende Dokumente auf der RFC-Website findet und die Suchergebnisse in einer interaktiven APP anzeigt. Um zum Beispiel RFC-Dokumente zu CSV zu finden:

```sh
x rfc : csv
```

![x rfc : 1](/de/image/mod/rfc.1_3.webp)
![x rfc : 2](/de/image/mod/rfc.1_4.webp)

In der interaktiven APP:

::::ul
:::li Linke Tabelle
Listet die Titel der Suchergebnisse auf, damit du die verwandten Dokumente schnell überblickst
:::

:::li Rechtes Vorschaufenster
Zeigt detaillierte Informationen zu den Suchergebnissen an, etwa Einleitung, URL und mehr
:::

:::li Nächste Schritte
Nachdem du ein Suchergebnis ausgewählt und die Eingabetaste gedrückt hast, erscheint ein Menü mit Shortcuts für die nächsten Schritte, etwa die Suchergebnisse zu exportieren oder die zugehörige URL im Browser zu öffnen
:::
::::

::: tip
Mit `x rfc :` findest du schnell RFC-Dokumente, sehr praktisch
:::

---
[Mehr] Weitere Informationen zum Modul rfc findest du auf der offiziellen x-cmd-Website – x-cmd.com/mod/rfc
