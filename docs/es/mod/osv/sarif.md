---
url: /es/mod/osv/sarif.md
---
# x osv sarif

Usar osv-scanner para analizar los paquetes instalados en el sistema o las dependencias de proyectos locales y generar un informe SARIF unificado

## Ejemplos

Analizar los paquetes instalados con apt y generar un informe SARIF unificado

```sh
x osv sarif dpkg
```

Analizar las dependencias de los proyectos npm del directorio especificado y generar un informe SARIF unificado

```sh
x osv sarif npm project/dir/
```

Generar un informe SARIF unificado en formato JSON analizando las dependencias de los proyectos pip del directorio especificado

```sh
x osv sarif pip project/dir/ --json
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | Analizar automáticamente las vulnerabilidades del sistema y de los proyectos (actualmente solo se admite el análisis automático de proyectos pip y npm) |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | Analizar los paquetes dpkg |
| [x osv sarif apk](#x-osv-sarif-apk) | Analizar los paquetes apk |
| [x osv sarif docker](#x-osv-sarif-docker) | Analizar las imágenes de Docker |
| [x osv sarif pip](#x-osv-sarif-pip) | Analizar los proyectos pip |
| [x osv sarif npm](#x-osv-sarif-npm) | Analizar los proyectos npm |


### x osv sarif auto

Analizar automáticamente las vulnerabilidades del sistema y de los proyectos (actualmente solo se admite el análisis automático de proyectos pip y npm)


- **Uso**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

Analizar los paquetes dpkg


- **Uso**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

Analizar los paquetes apk


- **Uso**:

```sh
x osv sarif apk
```

### x osv sarif docker

Analizar las imágenes de Docker


- **Uso**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen de Docker |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all` | Analizar todas las imágenes de Docker |


### x osv sarif pip

Analizar los proyectos pip


- **Uso**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del proyecto |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Generar salida en formato YAML |
| `--json` | Generar salida en formato JSON |
| `--csv` | Generar salida en formato CSV |


### x osv sarif npm

Analizar los proyectos npm


- **Uso**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del proyecto |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Generar salida en formato YAML |
| `--json` | Generar salida en formato JSON |
| `--csv` | Generar salida en formato CSV |
