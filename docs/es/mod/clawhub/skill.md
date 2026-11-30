---
url: /es/mod/clawhub/skill.md
---
# x clawhub skill

Gestión de habilidades (buscar/obtener/publicar/eliminar/transferir)

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | Explorar las habilidades más recientes |
| [x clawhub skill search](#x-clawhub-skill-search) | Buscar en el mercado de habilidades de ClawHub |
| [x clawhub skill get](#x-clawhub-skill-get) | Ver detalles de la habilidad |
| [x clawhub skill versions](#x-clawhub-skill-versions) | Listar todas las versiones de una habilidad |
| [x clawhub skill version](#x-clawhub-skill-version) | Ver detalles de una versión específica |
| [x clawhub skill scan](#x-clawhub-skill-scan) | Obtener los resultados del análisis de seguridad de la habilidad |
| [x clawhub skill file](#x-clawhub-skill-file) | Obtener un archivo de una habilidad |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | Obtener el estado de moderación de la habilidad |
| [x clawhub skill publish](#x-clawhub-skill-publish) | Publicar un paquete de habilidad (requiere iniciar sesión) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | Eliminar/restaurar una habilidad (requiere iniciar sesión) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | Renombrar el slug de la habilidad (requiere iniciar sesión) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | Combinar dos habilidades (requiere iniciar sesión) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | Gestionar la transferencia de propiedad de la habilidad (requiere iniciar sesión) |


### x clawhub skill explore

Explorar las habilidades más recientes


- **Uso**:

```sh
x clawhub skill explore [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--limit`, `-n` | Número de resultados (1-200, por defecto: 25) |
| `--sort` | Orden de clasificación (por defecto: newest) |
| `--cursor` | Cursor de paginación |
| `--non-suspicious-only` | Devolver solo las habilidades revisadas |
| `--json` | Salida en formato JSON |


### x clawhub skill search

Buscar en el mercado de habilidades de ClawHub


- **Uso**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Término de búsqueda |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--highlighted-only` | Devolver solo las habilidades destacadas/recomendadas |
| `--non-suspicious-only` | Devolver solo las habilidades revisadas |


### x clawhub skill get

Ver detalles de la habilidad


- **Uso**:

```sh
x clawhub skill get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


### x clawhub skill versions

Listar todas las versiones de una habilidad


- **Uso**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--limit`, `-n` | Elementos por página |
| `--cursor` | Cursor de paginación |


### x clawhub skill version

Ver detalles de una versión específica


- **Uso**:

```sh
x clawhub skill version <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |
| `#2` | Cadena de versión |


### x clawhub skill scan

Obtener los resultados del análisis de seguridad de la habilidad


- **Uso**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--version` | Especificar versión |
| `--tag` | Especificar etiqueta |


### x clawhub skill file

Obtener un archivo de una habilidad


- **Uso**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--filepath` | Ruta del archivo |
| `--version` | Especificar versión |
| `--tag` | Especificar etiqueta |


### x clawhub skill moderate

Obtener el estado de moderación de la habilidad


- **Uso**:

```sh
x clawhub skill moderate <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


### x clawhub skill publish

Publicar un paquete de habilidad (requiere iniciar sesión)


- **Uso**:

```sh
x clawhub skill publish [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--slug` | Slug de la habilidad |
| `--version` | Cadena de versión |
| `--archive` | Ruta del archivo comprimido |


### x clawhub skill delete

Eliminar/restaurar una habilidad (requiere iniciar sesión)


- **Uso**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


### x clawhub skill rename

Renombrar el slug de la habilidad (requiere iniciar sesión)


- **Uso**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug actual |
| `#2` | Slug nuevo |


### x clawhub skill merge

Combinar dos habilidades (requiere iniciar sesión)


- **Uso**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad de destino |
| `#2` | Slug de la habilidad de origen |


### x clawhub skill transfer

Gestionar la transferencia de propiedad de la habilidad (requiere iniciar sesión)


- **Ejemplos**:

Iniciar la transferencia de la habilidad

```sh
x clawhub skill transfer init my-skill target-user
```

Aceptar la transferencia de la habilidad

```sh
x clawhub skill transfer accept my-skill
```

Ver las transferencias entrantes

```sh
x clawhub skill transfer incoming
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | Iniciar la transferencia de propiedad de la habilidad |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | Aceptar la transferencia de la habilidad |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | Rechazar la transferencia de la habilidad |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | Cancelar la transferencia de la habilidad |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | Listar las transferencias entrantes |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | Listar las transferencias salientes |


### x clawhub skill transfer init

Iniciar la transferencia de propiedad de la habilidad


- **Uso**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |
| `#2` | Nombre de usuario de destino |


### x clawhub skill transfer accept

Aceptar la transferencia de la habilidad


- **Uso**:

```sh
x clawhub skill transfer accept <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


### x clawhub skill transfer reject

Rechazar la transferencia de la habilidad


- **Uso**:

```sh
x clawhub skill transfer reject <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


### x clawhub skill transfer cancel

Cancelar la transferencia de la habilidad


- **Uso**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug de la habilidad |


### x clawhub skill transfer incoming

Listar las transferencias entrantes


- **Uso**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

Listar las transferencias salientes


- **Uso**:

```sh
x clawhub skill transfer outgoing
```