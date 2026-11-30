---
url: /de/mod/kev/cookbook-1.md
---

# x kev - Abfragewerkzeug für bekannte ausgenutzte Schwachstellen (KEV)

## Einführung

Das Modul `x kev` ist ein Kommandozeilenwerkzeug, um den Katalog der Known Exploited Vulnerabilities (KEV) abzufragen. Es bietet zwei Hauptfunktionen: alle KEV-Schwachstellen auflisten und die Top-N-KEV-Schwachstellen auflisten.

## Verwendung

Das Modul `x kev` unterstützt die folgenden Unterbefehle:

### `ls`-Befehl

Listet alle Schwachstellen im KEV-Katalog auf.

```bash
x kev ls
```

Dieser Befehl gibt alle Schwachstelleninformationen des KEV-Katalogs aus.

### `top`-Befehl

Listet die Top-N-Schwachstellen im KEV-Katalog auf.

```bash
x kev top <number>
```

`<number>` steht für die Anzahl der aufzulistenden Schwachstellen. Um zum Beispiel die Top 100 Schwachstellen aufzulisten, verwendest du:

```bash
x kev top 100
```

Dieser Befehl gibt die Informationen zu den Top-N-Schwachstellen im KEV-Katalog aus.

## Anwendungsbeispiele

Hier sind einige Anwendungsbeispiele des Moduls `x kev`:

::::ul
:::li Alle KEV-Schwachstellen auflisten
```bash
x kev ls
```
Dieser Befehl listet alle Schwachstellen im KEV-Katalog auf.
:::

:::li Die Top 100 KEV-Schwachstellen auflisten
```bash
x kev top 100
```
Dieser Befehl listet die 100 einflussreichsten Schwachstellen im KEV-Katalog auf.
:::
::::

::: tip
Der KEV-Katalog stammt von CISA (Cybersecurity and Infrastructure Security Agency) und enthält Informationen zu Schwachstellen, die nachweislich in freier Wildbahn ausgenutzt wurden.
:::

## Weitere Informationen

Besuche unsere Homepage [https://x-cmd.com](https://x-cmd.com), um mehr zu erfahren.
