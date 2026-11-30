---
url: /de/start/airgap.md
---

# Air-Gap-Installation

Um x-cmd ohne Internetzugang zu installieren, hast du zwei Möglichkeiten:

- **Option 1**: SSH-Ein-Klick-Bereitstellung (x-cmd ist auf der externen Maschine installiert)
- **Option 2**: Manuelles Installationspaket (x-cmd ist auf der externen Maschine nicht installiert)

## Option 1: SSH-Ein-Klick-Bereitstellung

Wenn du x-cmd bereits nutzt, ist das die schnellste Methode.

::::ol
:::li Bereitstellungsbefehl ausführen
Vom externen Rechner auf das interne Ziel pushen:

```bash
x ssh setup user@hostname
```

Das erledigt automatisch: x-cmd-Code paketieren → per SSH/SCP hochladen → Installation ausführen → Startladung konfigurieren.
:::

:::li Installation prüfen
Per SSH in die Zielmaschine einloggen und prüfen:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip Voraussetzungen
- Auf der externen Maschine ist x-cmd installiert
- SSH-Zugang zur Zielmaschine ist möglich
- Übertragen wird **nur** der Code, **keine** eigenen Konfigurationen
:::

## Option 2: Manuelles Installationspaket

Wenn du x-cmd noch nicht hast oder nicht per SSH in interne Maschinen kommst, nimm das Installationspaket.

::::ol
:::li Herunterladen, übertragen und installieren
Auf der externen Maschine herunterladen, ins interne Netz übertragen und installieren:

```bash
# 1. Auf der externen Maschine herunterladen
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. latest.tgz auf die interne Maschine kopieren, dann entpacken und installieren
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li Installation prüfen
Shell-Konfiguration neu laden:

```bash
source ~/.bashrc
x version
```
:::
::::

## Vergleich

| Aspekt | Option 1: SSH-Bereitstellung | Option 2: Manuelles Paket |
|--------|-------------------------|--------------------------|
| Voraussetzung | Externe Maschine **hat** x-cmd | Externe Maschine **braucht** x-cmd **nicht** |
| Netzwerk | Erfordert SSH | Vollständig offline |
| Schritte | Ein Befehl | Herunterladen → Übertragen → Entpacken → Installieren |
| Einsatzfall | Interne Maschinen per SSH erreichbar | Vollständig abgeschottete Umgebungen |

## Nach der Installation verfügbar

Die folgenden Funktionen arbeiten komplett offline:

::::ul
:::li Shell-Erlebnis
[theme](/de/mod/theme.md)-Anpassung, intelligente Tab-Vervollständigung, Syntax-Highlighting, erweiterte History, schneller Verzeichniswechsel
:::

:::li Datei- und Systemwerkzeuge
Verbesserte Dateiliste ([ls](/de/mod/ls.md)), Pfadoperationen ([path](/de/mod/path.md)), Prozessübersicht ([ps](/de/mod/ps.md)), Plattenplatzbelegung ([df](/de/mod/df.md))
:::

:::li Entwicklungswerkzeuge
Git-Verbesserungen ([git](/de/mod/git.md)), Git-Konfiguration ([gitconfig](/de/mod/gitconfig.md)), Git-Hooks ([githook](/de/mod/githook.md)), Docker-Kurzbefehle ([docker](/de/mod/docker.md))
:::

:::li KI und lokales LLM
Unterstützung für lokale LLM-Frameworks ([llmf](/de/mod/llmf.md)) — lokal betriebene Open-Source-Modelle aufrufen
:::
::::

:::warning Eingeschränkte Funktionen
Diese brauchen Internetzugang:
- Paketinstallation ([env](/de/mod/env.md), [install](/de/mod/install.md))
:::

## Weiterführende Lektüre

- [Module Get Started](/de/mod/get-started.md) — Mehr über x-cmd-Module erfahren
- [Theme-Modul](/de/mod/theme.md) — Terminal-Erscheinungsbild konfigurieren
- [LLMF-Modul](/de/mod/llmf.md) — Unterstützung für lokale LLM-Frameworks
