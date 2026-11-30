---
url: /es/mod/cve.md
---
# x cve

La interfaz de línea de comandos de CVE, impulsada por x-cmd, obtiene índices CVE desde x-cmd/cve mediante curl.


::: tip x cve                          # explorar / fzf sobre todos los CVE en caché (primero los más nuevos)
- **Los 4 comandos que realmente vas a usar:**
  ```sh
  x cve info CVE-2024-0001       # buscar por id (o `x cve 2024-0001`)
  x cve detail CVE-2024-0001     # obtener el registro upstream COMPLETO (afectados, CWE, referencias, ADP)
  x shodan cve CVE-2024-0001     # enriquecer con Shodan: EPSS, KEV, exploits, avisos de fabricantes
  ```

  Consulta &lt;https://x-cmd.com/mod/cve&gt; y &lt;https://x-cmd.com/mod/shodan/cve&gt;.
- Sin clave de API, sin sudo, sin servicios en segundo plano. `x cve` es un módulo de shell ligero respaldado por TSV comprimidos con xz por año, publicados a diario en `github.com/x-cmd/cve/releases/download/data/`.
- **`x shodan cve` merece el salto extra** cuando necesitas saber «¿es explotable, a quién afecta, cuál es el parche?» — Shodan agrega EPSS, la lista KEV, análisis de explotación y avisos de fabricantes que el propio registro CVE no incluye.
- Acierto de caché desde la segunda llamada: el año en curso se refresca cada 1 día y los años anteriores se mantienen en caché 180 días.
- Abreviaturas: `x cve 2026` equivale a `x cve year --tsv 2026`; `x cve 2026-9999` equivale a `x cve info CVE-2026-9999`; `x cve 2026-05` equivale a `x cve year 2026 | grep CVE-2026-05`.
- Para el registro upstream completo (productos afectados, CWE, referencias, cronología, ADP), usa `x cve detail CVE-YYYY-NNNN`.
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cve info](/es/mod/cve/info.md) | Buscar uno o varios registros CVE por id (capa por año reducida; solo campos rápidos) |
| [x cve detail](/es/mod/cve/detail.md) | Obtener el registro upstream COMPLETO de CVEProject/cvelistV5 (productos afectados, CWE, referencias, métricas, cronología, ADP) |
| [x cve year](/es/mod/cve/year.md) | Explorar los CVE publicados en un año concreto |
| [x cve recent](/es/mod/cve/recent.md) | Mostrar los CVE publicados más recientemente |
| [x cve ls](/es/mod/cve/ls.md) | transmits todas las filas CVE en caché. TTY → selector fzf; tubería → TSV. Se actualiza automáticamente el año actual y el anterior si están obsoletos (&gt;1h). |
| [x cve fz](/es/mod/cve/fz.md) | Selector fzf interactivo sobre todos los CVE en caché |
| [x cve update](/es/mod/cve/update.md) | Actualizar la caché local de CVE (manifiesto + todos los archivos de año) |
| [x cve data](/es/mod/cve/data.md) | Gestionar la caché local de CVE; consultar su ubicación, estado y URL base |
| [x cve repo](/es/mod/cve/repo.md) | Gestionar un clon local completo de CVEProject/cvelistV5 (obsoleto) |
| [x cve --](/es/mod/cve/--.md) | Atajo de `x cve info`: trata el argumento sin opciones como un id de CVE |
