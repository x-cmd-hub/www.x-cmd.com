---
url: /es/mod/osv/cookbook-1.md
---

# x osv - Herramienta de escaneo y consulta de vulnerabilidades de código abierto

El módulo `x osv` es una herramienta de línea de comandos para interactuar con el proyecto OSV (Open Source Vulnerabilities). El proyecto OSV busca ofrecer una base de datos de vulnerabilidades de software de código abierto unificada y de fácil acceso, con su sitio web oficial en [https://osv.dev](https://osv.dev). `x osv` ayuda a desarrolladores y usuarios a obtener con facilidad información sobre vulnerabilidades de código abierto e integra herramientas de escaneo para abordar mejor los problemas de seguridad del software.

::: tip
OSV es una base de datos de vulnerabilidades de código abierto que admite varios ecosistemas, entre ellos PyPI, npm, Go, etc.
:::

## Consultar información de vulnerabilidades

El comando `x osv q` se usa para consultar las vulnerabilidades de un paquete y una versión concretos. Puedes especificar el nombre del paquete (`-p` o `--pkg`), el número de versión (`-v` o `--version`) o el hash de commit (`-c` o `--commit`) para hacer la consulta.

```bash
# Consultar las vulnerabilidades de jq en la versión 1.7.1
x osv q -p jq -v 1.7.1

# Consultar las vulnerabilidades de OSS-Fuzz y jq
x osv q -p OSS-Fuzz,jq

# Consultar las vulnerabilidades de un commit concreto
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Obtener los detalles de una vulnerabilidad

El comando `x osv vuln` se usa para obtener información detallada de una vulnerabilidad concreta. Puedes introducir directamente el ID de la vulnerabilidad (por ejemplo, `OSV-2020-111`, sin distinguir mayúsculas de minúsculas) y usar opcionalmente los parámetros `--json` o `--yml` para indicar el formato de salida.

```bash
# Obtener la información de la vulnerabilidad OSV-2020-111
x osv vuln OSV-2020-111

# Obtener la información de la vulnerabilidad OSV-2020-111 y mostrarla en formato JSON
x osv vuln --json OSV-2020-111
```

## Listar los ecosistemas admitidos

El comando `x osv eco` lista todos los ecosistemas admitidos por OSV.

```bash
x osv eco
```

## Escanear vulnerabilidades con osv-scanner

El comando `x osv scanner` usa la herramienta `osv-scanner` para buscar dependencias en distintos medios (por ejemplo, directorios de proyecto, archivos) y contrastar los resultados con la base de datos de OSV.

```bash
# Escanear las dependencias del directorio del proyecto
x osv scanner project/dir/

# Escanear archivos concretos (por ejemplo, requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
El comando `osv scanner fix` (función experimental) analiza manifiestos y/o archivos de bloqueo en busca de vulnerabilidades y propone correcciones
:::

## Generar informes SARIF

El comando `x osv sarif` usa `osv-scanner` para escanear los paquetes instalados en el sistema o las dependencias del proyecto local y generar informes SARIF (Static Analysis Results Interchange Format) unificados. Puedes elegir qué gestores de paquetes escanear (por ejemplo, `dpkg`, `apk`, `pip`, `npm`, `docker`) y especificar el formato de salida (por ejemplo, `--json`, `--yml`, `--csv`).

```bash
# Escanear los paquetes de dpkg y generar el informe SARIF
x osv sarif dpkg

# Escanear las dependencias npm del proyecto en el directorio indicado y generar el informe SARIF en formato JSON
x osv sarif npm project/dir/ --json

# Escanear las dependencias pip del proyecto en el directorio indicado y generar el informe SARIF
x osv sarif pip project/dir/
```

::: tip
El comando `x osv sarif auto` (función experimental) escanea automáticamente las vulnerabilidades del sistema y del proyecto (actualmente solo admite el escaneo automático de proyectos pip y npm)
:::

## Buscar en el sitio web de osv.dev

El comando `x osv :` (usando `:` como prefijo) busca el contenido indicado en el sitio web de osv.dev. El comando `x osv ::` (usando `::` como prefijo) busca ese mismo contenido en osv.dev y lo resume con IA.

```bash
# Buscar en el sitio de osv.dev las vulnerabilidades relacionadas con "git"
x osv : git

# Buscar "git" en el sitio de osv.dev y resumirlo con IA
x osv :: git
```

## Resumen

`x osv` ofrece un conjunto completo de herramientas para consultar, escanear y analizar vulnerabilidades de software de código abierto. Combinando distintos comandos y parámetros puedes gestionar y resolver con eficacia los problemas de seguridad de tus proyectos. Visita [https://x-cmd.com](https://x-cmd.com) para saber más.
