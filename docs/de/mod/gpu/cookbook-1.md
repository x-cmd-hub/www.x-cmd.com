---
url: /de/mod/gpu/cookbook-1.md
---

# GPU-Auslastung unter macOS prüfen, kein Hin-und-Her-Wechseln mehr

Die GPU-Auslastung unter macOS zu prüfen ist überraschend mühsam — der System Report liefert nur Hardwareinformationen, und die Aktivitätsanzeige zeigt keine GPU-Auslastung. Wenn du Modelle ausführst oder Grafikprobleme debuggst, willst du oft wissen, ob die GPU überhaupt etwas tut, aber es gibt keinen Ort, an dem du Hardwareinformationen und aktuelle Last zusammen siehst.

`x gpu` vereint Hardwareinformationen und Echtzeit-Auslastung in einem einzigen Kommando.

## Schnellstart

```bash
x gpu          # Hardwareinfo + Echtzeit-Auslastung
```

![x gpu](/de/image/mod/gpu.1_1.webp)

Subkommandos für unterschiedliche Bedürfnisse:

- **`x gpu`**: Hardwareinformationen und Echtzeit-Auslastung in einer Ansicht, das umfassendste
- **`x gpu info`**: nur Hardwareinformationen — GPU-Modell, Kernanzahl, Metal-Version und weitere statische Felder
- **`x gpu stat`**: nur Echtzeit-Auslastung — GPU-Auslastung und Speicherbelegung

## FAQ

### Q: Welche Metriken umfasst die GPU-Auslastung?

`x gpu stat` gibt drei Dimensionen der Auslastung aus: **GPU utilization** (gesamte Rechenlast), **Renderer utilization** (Last der Render-Pipeline) und **Tiler utilization** (Last der Vertex-Verarbeitung). Für eine vollständige Beurteilung brauchst du alle drei — nur eine zu betrachten kann in die Irre führen.

### Q: Warum zeigt info auch Informationen zum Display?

Das Kommando `system_profiler SPDisplaysDataType` von macOS liefert GPU- und Display-Informationen gemeinsam. `x gpu info` behält das bei, sodass du die volle Grafikfähigkeit des Rechners mit einem Kommando bewerten kannst — GPU-Spezifikation, Metal-Fähigkeiten und angeschlossene Displays.

### Q: Wie hängen die Metal-Fähigkeitsfelder mit der tatsächlichen Leistung zusammen?

`raytracing: True` bedeutet, dass die Hardware Raytracing-Beschleunigung unterstützt, die tatsächliche Leistung hängt aber vom GPU-Modell ab — die Raytracing-Leistung eines M1 liegt weit unter der eines M3. Diese Felder eignen sich besser dazu, **die Verfügbarkeit von Funktionen festzustellen** (kann es laufen), statt Leistung zu bewerten (wie schnell). Für die Leistungsbeurteilung nutze die Echtzeit-Auslastung von `x gpu stat`.

### Q: Warum kann ich unter Linux keine Auslastungsdaten für NVIDIA-GPUs auslesen?

`x gpu stat` liest unter Linux `gpu_busy_percent` und `mem_busy_percent` aus `/sys/class/drm/card*/device/`, ganz ohne Abhängigkeiten. Allerdings stellt der proprietäre Treiber von NVIDIA (das Kernel-Modul `nvidia`) **über das DRM-Subsystem keine vollständigen Auslastungsdaten bereit** — unter `/sys/class/drm/` fehlen womöglich die passenden Einträge oder die Daten sind leer.

### Q: Was ist der Unterschied zwischen den Daten der integrierten und der dedizierten GPU bei Notebooks mit zwei GPUs?

Linux-Notebooks haben häufig eine integrierte GPU (Intel/AMD) plus eine dedizierte GPU (NVIDIA). `x gpu` listet alle GPU-Geräte unter `/sys/class/drm/` auf, aber beachte:

- Die Auslastungsdaten der integrierten GPU sind üblicherweise vollständig und verfügbar
- Bei der dedizierten GPU hängen die Auslastungsdaten vom Treibertyp ab
- Nach dem Umschalten der aktiven GPU (z. B. mit `prime-run` oder `optimus-manager`) erzwingst du mit `x gpu info --fresh` eine Aktualisierung des Caches
