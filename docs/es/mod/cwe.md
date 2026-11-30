---
url: /es/mod/cwe.md
---
# x cwe

La interfaz de línea de comandos de CWE, impulsada por x-cmd, obtiene el catálogo MITRE CWE mediante curl.


::: tip
- No se necesita clave de API. Los datos provienen directamente del catálogo público MITRE CWE.
- La primera llamada descarga `2000.csv.zip` (~640 KB) y lo almacena en la caché local.
- El catálogo en caché cambia rara vez (TTL de 30 días); fuerce una actualización con `x cwe update`.
- El catálogo es grande (969+ entradas): use `x cwe fz` para navegar de forma interactiva o `x cwe ls --tsv | grep <pattern>` para scripts.
- Para el registro completo (descripción, debilidades relacionadas, mitigaciones, consecuencias, ejemplos observados), use `x cwe info CWE-NNN`.
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cwe info](/es/mod/cwe/info.md) | Consultar uno o varios registros CWE por id (descripción completa, debilidades relacionadas, mitigaciones, consecuencias, etc.) |
| [x cwe ls](/es/mod/cwe/ls.md) | Transmitir todas las filas CWE en caché. TTY → selector fzf; tubería → TSV. Se actualiza automáticamente si la caché está obsoleta (&gt;30 días). |
| [x cwe fz](/es/mod/cwe/fz.md) | Selector interactivo de fzf sobre todos los CWE en caché |
| [x cwe update](/es/mod/cwe/update.md) | Actualizar la caché local de CWE desde MITRE |
| [x cwe data](/es/mod/cwe/data.md) | Gestionar la caché local de CWE; consultar su ubicación, estado y URL base |
| [x cwe --](/es/mod/cwe/--.md) | atajo de `x cwe info` — tratar el argumento simple como un id de CWE |
