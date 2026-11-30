---
url: /de/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## Überblick

tcsh ist eine C-Shell mit programmierbarer Befehlszeilen-Vervollständigung, Befehlszeilen-Bearbeitung und weiteren Funktionen. Das x-cmd-Toolkit integriert sich in tcsh, um dessen Funktionsumfang und Bedienung zu verbessern.

## x-cmd installieren

::::ol
:::li Mit curl
Lade x-cmd in tcsh mit curl herunter und installiere es:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li Mit wget
Lade x-cmd in tcsh mit wget herunter und installiere es:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li Vorhandene x-cmd-Installation aktivieren
Wenn x-cmd bereits installiert ist, die Befehle in tcsh aber nicht gefunden werden, führe den folgenden Befehl aus, um es zu aktivieren:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## FAQ

:::details Support-Status {open}
**Unterstützte Systeme/Umgebungen:** Linux, MacOS, WSL, Cygwin, MSYS2 (etwa Gitbash)

**Werkzeuge von x-cmd:**
- [Gängige Befehls-Wrapper](/de/mod/zuz.md): cd, ip, ps, tar, apt, brew usw., schlauer als die nativen Befehle
- [Schlanke Paketverwaltung](/de/pkg/.md): In Shell und awk implementiert, um schnell gängige Software zu beschaffen
- [Praktische Website-CLI](/de/mod/cht.md): API-Wrapper für github.com, cht.sh usw.
- [KI-Werkzeuge](/de/mod/openai.md): CLI für ChatGPT/Gemini/Jina.ai usw.

**Hinweis**: Die obige Unterstützung befindet sich derzeit in der Beta-Phase.
:::
