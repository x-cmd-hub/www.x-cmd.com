---
url: /es/mod/osv.md
---
# x osv

El módulo `osv` es la CLI del proyecto OSV (Open Source Vulnerabilities). Se utiliza principalmente para obtener información sobre vulnerabilidades de código abierto e integrar herramientas de análisis de vulnerabilidades, para ayudar a desarrolladores y usuarios a abordar mejor los problemas de seguridad del software.

OSV es un proyecto de código abierto iniciado por Google, cuyo objetivo es proporcionar una base de datos unificada y de fácil acceso de vulnerabilidades del software de código abierto. Su sitio web oficial es https://osv.dev.

## Ejemplos

Obtener la información de una vulnerabilidad a partir de su ID ( osv-*, cve-*, etc. no distingue mayúsculas y minúsculas )

```sh
x osv osv-2020-111
```

Usar osv-scanner para analizar los paquetes instalados en el sistema o las dependencias de proyectos locales y generar un informe SARIF unificado

```sh
x osv sarif
```

Generar un informe SARIF unificado en formato JSON analizando las dependencias de los proyectos pip del directorio especificado

```sh
x osv sarif pip --json "<project dir>"
```

Consultar las vulnerabilidades de la versión especificada del software

```sh
x osv q -p jq -v 1.7.1
```

Consultar las vulnerabilidades del software especificado

```sh
x osv q -p OSS-Fuzz,jq
```

Obtener la información de vulnerabilidad de OSV-2020-111 y mostrarla en formato JSON.

```sh
x osv vuln --json OSV-2020-111
```

Buscar en el sitio web osv.dev vulnerabilidades relacionadas con git.

```sh
x osv : git
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x osv ls](/es/mod/osv/ls.md) | Listar todos los Cloud Storage |
| [x osv q](/es/mod/osv/q.md) | Consultar las vulnerabilidades de un paquete y una versión dados |
| [x osv eco](/es/mod/osv/eco.md) | Listar los ecosistemas compatibles con OSV |
| [x osv scanner](/es/mod/osv/scanner.md) | Buscar vulnerabilidades con osv-scanner |
| [x osv sarif](/es/mod/osv/sarif.md) | Usar osv-scanner para analizar los paquetes instalados en el sistema o las dependencias de proyectos locales y generar un informe SARIF unificado |
| [x osv vuln](/es/mod/osv/vuln.md) | Obtener información de una vulnerabilidad a partir de su ID |
| [x osv ddgo](/es/mod/osv/ddgo.md) | Buscar en el sitio web osv.dev el contenido especificado |
| [x osv ddgoai](/es/mod/osv/ddgoai.md) | Buscar contenido específico en el sitio osv.dev y resumirlo con IA |
