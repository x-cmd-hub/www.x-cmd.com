---
url: /de/mod/cve.md
---
# x cve

Die CVE-Kommandozeilenoberfläche, angetrieben von x-cmd, lädt CVE-Indizes über curl aus x-cmd/cve.


::: tip x cve                          # alle zwischengespeicherten CVEs durchsuchen / fzf (neueste zuerst)
- **Die 4 Befehle, die du tatsächlich brauchst:**
  ```sh
  x cve info CVE-2024-0001       # nach id nachschlagen (oder `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # den VOLLSTÄNDIGEN Upstream-Datensatz holen (betroffen, CWE, Referenzen, ADP)
  x shodan cve CVE-2024-0001     # mit Shodan anreichern: EPSS, KEV, Exploits, Herstellerhinweise
  ```

  Siehe &lt;https://x-cmd.com/mod/cve&gt; und &lt;https://x-cmd.com/mod/shodan/cve&gt;.
- Kein API-Schlüssel, kein sudo, keine Hintergrunddienste. `x cve` ist ein schlankes Shell-Modul, das auf jährlichen xz-komprimierten TSVs basiert, die täglich unter `github.com/x-cmd/cve/releases/download/data/` veröffentlicht werden.
- **`x shodan cve` ist den zusätzlichen Sprung wert**, wenn du wissen musst, ob etwas ausnutzbar ist, wen es betrifft und wie der Patch lautet — Shodan bündelt EPSS, die KEV-Liste, Exploit-Beschreibungen und Herstellerhinweise, die der CVE-Datensatz selbst nicht enthält.
- Ab dem zweiten Aufruf Cache-Treffer — das laufende Jahr wird alle 1 Tag aktualisiert, ältere Jahre bleiben 180 Tage zwischengespeichert.
- Kurzformen: `x cve 2026` ist `x cve year --tsv 2026`; `x cve 2026-9999` ist `x cve info CVE-2026-9999`; `x cve 2026-05` ist `x cve year 2026 | grep CVE-2026-05`.
- Für den vollständigen Upstream-Datensatz (betroffene Produkte, CWE, Referenzen, Zeitlinie, ADP) verwende `x cve detail CVE-YYYY-NNNN`.
:::


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cve info](/de/mod/cve/info.md) | Ein oder mehrere CVE-Datensätze nach id nachschlagen (schlanker Jahres-Cache; nur Schnellfelder) |
| [x cve detail](/de/mod/cve/detail.md) | Den VOLLSTÄNDIGEN Upstream-Datensatz von CVEProject/cvelistV5 holen (betroffene Produkte, CWE, Referenzen, Metriken, Zeitlinie, ADP) |
| [x cve year](/de/mod/cve/year.md) | Im vergebenen Jahr veröffentlichte CVEs durchsuchen |
| [x cve recent](/de/mod/cve/recent.md) | Die zuletzt veröffentlichten CVEs anzeigen |
| [x cve ls](/de/mod/cve/ls.md) | Alle zwischengespeicherten CVE-Zeilen streamen. TTY → fzf-Auswahl; Pipe → TSV. Aktualisiert dieses Jahr und das Vorjahr automatisch, wenn veraltet (&gt;1h). |
| [x cve fz](/de/mod/cve/fz.md) | Interaktiver fzf-Auswahl über alle zwischengespeicherten CVEs |
| [x cve update](/de/mod/cve/update.md) | Lokalen CVE-Cache aktualisieren (Manifest + jede Jahresdatei) |
| [x cve data](/de/mod/cve/data.md) | Lokalen CVE-Cache verwalten; Pfad, Status und Basis-URL abfragen |
| [x cve repo](/de/mod/cve/repo.md) | Ein vollständiges lokales Klon von CVEProject/cvelistV5 verwalten (veraltet) |
| [x cve --](/de/mod/cve/--.md) | `x cve info` Kurzform — Argument ohne Option als CVE-id behandeln |
