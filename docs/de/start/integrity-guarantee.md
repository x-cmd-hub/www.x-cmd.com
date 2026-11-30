---
url: /de/start/integrity-guarantee.md
---

# Wir verwenden `hashsum` für die Integritätsgarantie des Versionscodes

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

Dieser Wert definiert die Prüfsumme der aktuellen Version. Er lässt sich mit der Datei `version_sum` im Verzeichnis `$___X_CMD_ROOT_METADATA` vergleichen. Stimmt er nicht überein, wurde der Code der aktuellen Version manipuliert.

Du kannst die Integrität der aktuellen Version auch direkt mit `x version verify` überprüfen.
