---
url: /es/mod/claude/session.md
---
# x claude session

Gestionar las sesiones locales de Claude Code

## Ejemplos

Iniciar la app FZF para explorar y gestionar interactivamente las sesiones locales (alias de `x claude sess fz`)

```sh
x claude sess
```

Listar las sesiones de todos los proyectos en formato TSV

```sh
x claude sess ls -a -t
```

Previsualiza la eliminación de una sesión sin borrarla realmente

```sh
x claude sess rm --dry-run <sessionId>
```

Eliminar varias sesiones locales especificadas

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

Previsualiza una sesión en forma concisa y legible

```sh
x claude sess preview <sessionId>
```

Extraer el contenido de la sesión especificada al directorio predeterminado

```sh
x claude sess extract --session <sessionId>
```

Extraer el contenido de la sesión especificada al directorio ./out

```sh
x claude sess extract --session <sessionId> --output ./out
```

Exportar los datos de sesión del proyecto actual

```sh
x claude sess export
```

Exportar los datos de sesión del proyecto actual al archivo backup.tar.gz

```sh
x claude sess export -p . -o backup.tar.gz
```

Exporta los datos de sesión del proyecto actual y súbelos a hub

```sh
x claude sess export -o -
```

Importar los datos de sesión desde backup.tar.gz al proyecto actual

```sh
x claude sess import backup.tar.gz
```

Importar datos de sesión desde backup.tar.gz al proyecto especificado

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | Iniciar la app FZF para explorar y gestionar interactivamente las sesiones locales |
| [x claude session ls](#x-claude-session-ls) | Listar las sesiones almacenadas localmente |
| [x claude session rm](#x-claude-session-rm) | Eliminar las sesiones locales especificadas |
| [x claude session cat](#x-claude-session-cat) | Imprimir los datos de conversación de una sesión especificada |
| [x claude session preview](#x-claude-session-preview) | Previsualiza una sesión en forma concisa y legible |
| [x claude session extract](#x-claude-session-extract) | Extraer el contenido de la sesión en un directorio estructurado |
| [x claude session export](#x-claude-session-export) | Exportar los datos de sesión del proyecto a un archivo de copia de seguridad |
| [x claude session import](#x-claude-session-import) | Importar datos de sesión desde un archivo de copia de seguridad al proyecto |


### x claude session fz

Iniciar la app FZF para explorar y gestionar interactivamente las sesiones locales


- **Uso**:

```sh
x claude session|sess fz
```

### x claude session ls

Listar las sesiones almacenadas localmente


- **Uso**:

```sh
x claude session|sess ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all`, `-a` | Lista las sesiones de todos los proyectos |
| `--project`, `-p` | Listar solo las sesiones del proyecto actual |
| `--csv`, `-c` | Salida de resultados en formato CSV |
| `--tsv`, `-t` | Generar los resultados en formato TSV |
| `--json`, `-j` | Salida de resultados en formato JSON |


### x claude session rm

Eliminar las sesiones locales especificadas


- **Uso**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | ID de sesión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--forced`, `-f` | Forzar la eliminación sin confirmación |
| `--dry-run` | Mostrar qué se eliminaría sin realizar ninguna eliminación |


### x claude session cat

Imprimir los datos de conversación de una sesión especificada


- **Uso**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de sesión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--full` | Mostrar la conversación completa |
| `--part` | Mostrar solo la primera y la última interacción |
| `--csv`, `-c` | Salida de resultados en formato CSV |
| `--tsv`, `-t` | Generar los resultados en formato TSV |
| `--json`, `-j` | Salida de resultados en formato JSON |


### x claude session preview

Previsualiza una sesión en forma concisa y legible


- **Uso**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de sesión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--full` | Previsualizar la conversación completa |
| `--part` | Mostrar solo la primera y la última interacción |


### x claude session extract

Extraer el contenido de la sesión en un directorio estructurado


- **Uso**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--session` |  | Especificar el ID de sesión |
| `--output` |  | Especificar la ruta del directorio de salida (opcional) |


### x claude session export

Exportar los datos de sesión del proyecto a un archivo de copia de seguridad


- **Uso**:

```sh
x claude session|sess export [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Especificar la ruta del proyecto a exportar |
| `-o`, `--output` |  | Especificar la ruta del archivo de salida, usar "-" para subir a hub |


### x claude session import

Importar datos de sesión desde un archivo de copia de seguridad al proyecto


- **Uso**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de copia de seguridad |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Especificar la ruta del proyecto al que importar |
| `-i`, `--input` |  | Especificar la ruta del archivo de copia de seguridad de entrada |
