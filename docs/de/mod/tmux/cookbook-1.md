---
url: /de/mod/tmux/cookbook-1.md
---

# Tmux schwer zu konfigurieren oder schwer zu bedienen? `x tmux` senkt die Kosten für Einstieg und täglichen Einsatz

![x tmux](/de/image/mod/tmux.1_1.webp)

Über tmux wird gerne mit persistenten Remote-Sitzungen und mehreren Panes auf einem Bildschirm geworben — klingt gut. Wenn du es aber wirklich ausprobierst, verschiebt sich die Geschichte: Was ist das Präfix, wie hängen Sitzungen und Fenster ineinander, wo fängt man mit `.tmux.conf` an. Doku und Beiträge stapeln sich, **aber die Kernbefehle bleiben verstreut** — und die Begeisterung kühlt oft ab, bevor du weit kommst.

Der Punkt des `tmux`-Moduls ist einfach: **die Hürde zum Benutzen von tmux nehmen** — du solltest nicht erst zum „Config-Experten“ werden müssen, bevor es sich brauchbar anfühlt. Tmux lohnt sich für die lange Nutzung; der Einstieg sollte nicht heißen „zuerst eine halbe Seite Konfiguration fertigstellen“.

**`x tmux` legt zuerst die Ebene bereit, die du für die tägliche Arbeit brauchst**: Farbe, Maus, Scrollen, ein Rechtsklick-Menü, Kopieren, Statusleiste — die kleinen, aber nötigen Stücke — damit du eine Grundlage hast, von der du starten kannst, und tiefer graben kannst, wenn du willst. Es ersetzt tmux nicht; es ist ein schnellerer Weg, tmux für echte Aufgaben zum Laufen zu bringen.

## Erste Schritte

::::ol
:::li Konfiguration initialisieren
Führe in einem Terminal **`x tmux --setup`** aus und starte tmux neu oder öffne eine neue Sitzung, damit die Konfiguration wirkt.
:::

:::li Schnell an eine Sitzung anhängen oder eine anlegen
Führe **`x tmux :session-name`** aus (zum Beispiel **`x tmux :asd`**).
:::

:::li Alltag in tmux
Wechsle mit der Maus zwischen Panes und ziehe Trenner; um das **Popup-Menü** zu öffnen, drücke <kbd>Control</kbd> + <kbd>b</kbd> (Präfix), **dann** <kbd>b</kbd>
:::

:::li Hilfe und Unterbefehle
Führe **`x tmux --help`** aus oder lies die Modul-Doku von x-cmd und kombiniere native tmux-Parameter nach Bedarf.
:::
::::

::: tip
Für einen schnellen Praxistest: Führe **`x tmux --setup`** aus, dann **`x tmux :any-session-name-you-like`**. Drücke in tmux <kbd>Control</kbd> + <kbd>b</kbd>, **danach** <kbd>b</kbd>, um das **Popup-Menü** zu öffnen.
:::

## Was dieses Modul löst

::::ul
:::li Konfiguration ist lästig? Ein Befehl reicht
```sh
x tmux --setup
```

**Wenn du `.tmux.conf` selbst schreibst oder aus Teilen zusammenschusest**, **fehlt nur ein Stück und das Erlebnis verliert oft an Wirkung**; was dich wirklich nervt, sind meist diese Interaktionsbedürfnisse:

1. **Anzeige**: Ob True Color und Themes zu deinem Terminal passen, wie die Statusleiste lesbar ist — sonst sieht die Sitzung grau und schwer lesbar aus.
2. **Maus und Scrollen**: Klicks auf Panes, Ziehen von Trennern, ob sich das Mausrad richtig anfühlt — ohne das starrst du Tastenkombinationen nach.
3. **Kopieren und die System-Zwischenablage**: Ob Markierungen in der Zwischenablage landen und mit dem Einfügen des Terminals zusammenspielen.
4. **Rechtsklick-Menü**: Häufige Aktionen aus dem Menü — Teilen, neue Fenster, Sitzungsbaum, neues oder schließen von Fenster beziehungsweise Sitzung; **wechsle ich Maschine, Terminal oder tmux-Version, musst du das oft neu ergründen**.

**`x tmux --setup` setzt eine kuratierte Voreinstellung**: x-cmd pflegt diese Konfiguration im Quellbaum und bindet sie in `~/.tmux.conf` ein (die Datei wird bei Bedarf angelegt). Die genannten Bereiche sind mit auf typische Nutzung ausgerichteten Voreinstellungen abgedeckt; nach einem Neustart oder einer neuen tmux-Sitzung läuft du mit diesem Stack. Für eigene Anpassungen hängst du in `~/.tmux.conf` eigene Snippets an oder überschreibst sie.
:::

:::li Befehle und Tasten sind schwer zu merken? Starte mit diesem Akkord

Drücke <kbd>Control</kbd> + <kbd>b</kbd> (Präfix), **dann** <kbd>b</kbd>


Das öffnet das **Popup-Menü** — Teilen, neue Fenster, Sitzungsbaum und andere häufige Aktionen liegen dort; die komplette Shortcut-Tabelle musst du am ersten Tag nicht auswendig lernen.
![x tmux popup](/de/image/mod/tmux.1_2.webp)
:::

:::li Vergisst du ständig, wie du in eine Sitzung kommst? Merke dir nur `x tmux :<session-name>`
Früher hast du erst geprüft, ob die Sitzung schon existiert:
1. **Keine Sitzung** → **`tmux new -s session-name`** (oder `new-session`)
2. **Sitzung existiert** → **`tmux attach -t session-name`**
3. Oft zwischendurch **`tmux ls`**, um zu sehen, was läuft

Jetzt reicht **`x tmux :<session-name>`**, zum Beispiel:

```sh
# An asd anhängen; eine Sitzung namens asd anlegen, falls sie noch nicht existiert
x tmux :asd
```
![x tmux quick_session](/de/image/mod/tmux.1_3.webp)
:::

:::li Wie installiert man tmux? Überlass es `x tmux`
`x tmux` erkennt, ob tmux installiert ist, und **lädt es bei Bedarf herunter**, wenn es fehlt, und startet dann ganz normal
:::
::::

## FAQ

:::details Wie unterscheidet sich `x tmux` von einer reinen tmux-Installation? {open}
1. Die **Einstiegsebene** soll dich schnell an ein **nutzbares tmux** bringen: ab Werk sind Maus, **Popup-Menü**, Zwischenablage und Scrollen, Statusleiste verbunden — die **Grundinteraktion** funktioniert ab der ersten Sitzung.
2. Sitzungs-Shortcuts, Aliasse und Menüs reduzieren das, was du merken musst. **Ausgeführt wird weiterhin der Systembefehl `tmux`** — die offizielle Syntax und Unterbefehle (wie `attach`, `ls`) funktionieren weiter; du wirst nicht in eine parallele Grammatik eingesperrt.
:::

:::details Du hast schon eine eigene `.tmux.conf`? {open}
Behandle, was x-cmd liefert, als **Grundlage**: In deiner eigenen Datei kannst du nach Belieben überschreiben oder anfügen; sie bleibt mit dem originalen tmux kompatibel. Um die x-cmd-Integration zu entfernen:

```sh
x tmux --clear
```

:::

:::details Kopieren, Maus oder Scrollen verhält sich nicht wie in der Doku? {open}
Zwischenablage, Mausrad und Rechtsklick-Verhalten hängen von **tmux-Version, Terminal und Betriebssystem** ab — deine lokale Umgebung hat Vorrang; das Setup deckt die üblichen Fälle ab, eventuell brauchst du trotzdem eine kleine lokale Anpassung.
:::

:::details Wie füge ich Symbole oder Pfeile zur Statusleiste hinzu? {open}
1. Das Modul **`x font`** wird empfohlen, um [Nerd Fonts](https://www.nerdfonts.com/) zu installieren und dein Terminal auf eine dieser Schriften zu setzen; mehr Details → [font-Modul](/de/mod/font.md)
2. Füge in `~/.tmux.conf` Folgendes <mark>über</mark> der Zeile `# boot up x-cmd` hinzu (speichern, dann tmux neu starten oder neu laden, damit es wirkt):

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
