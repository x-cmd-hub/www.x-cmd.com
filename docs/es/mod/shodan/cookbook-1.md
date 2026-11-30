---
url: /es/mod/shodan/cookbook-1.md
---

# x shodan - Interfaz de línea de comandos de Shodan

`x shodan` es una interfaz de línea de comandos para Shodan basada en `x-cmd`, que te permite usar cómodamente la API de Shodan para buscar y analizar información de red. Está implementada principalmente con posix shell, awk y curl.

## Configuración inicial y clave de API

Antes de empezar a usar `x shodan` necesitas una clave de API de Shodan. Puedes obtenerla en el [sitio oficial de Shodan](https://account.shodan.io/).

Una vez que tengas la clave, puedes configurarla de dos formas:

**Método 1: Inicialización interactiva**

Ejecuta el comando `x shodan init` y el programa te guiará para introducir la clave de API y guardarla en el archivo de configuración local.

```bash
x shodan init
```

**Método 2: Configuración desde la línea de comandos**

Usa el parámetro `--cfg` para indicar la clave de API directamente:

```bash
x shodan --cfg key=<your_API_key>
```

También puedes usar el parámetro `--cfg` para configurar un proxy:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

Ver la configuración actual:

```bash
x shodan --cfg cat
```

## Funciones principales

`x shodan` ofrece un amplio abanico de funciones y cubre la mayoría de las capacidades de la API de Shodan, entre ellas:

### Buscar información de hosts

Usa el comando `host` para buscar información de hosts. Puedes indicar distintos criterios de búsqueda:

```bash
x shodan host <search_keyword>
```

Por ejemplo, para buscar todos los hosts con el puerto 22 abierto:

```bash
x shodan host port:22
```

El comando `--|search` es una abreviatura de `x shodan host search`:

```bash
x shodan --|search port:22
```

Puedes usar el parámetro `--facet` para indicar los atributos de los que quieres obtener un resumen:

```bash
x shodan --|search --facet country,os port:22
```

Listar todas las facetas de búsqueda:

```bash
x shodan --|search facet
```

Listar todas las opciones filtrables de la búsqueda:

```bash
x shodan --|search filter
```

### Obtener la IP actual

Usa el comando `ip` o `myip` para obtener la dirección IP externa del host actual:

```bash
x shodan ip
```

### Consultar la base de datos de Internet (InternetDB)

Usa el comando `idb` o `internetdb` para consultar en la base de datos de Internet de Shodan la información de una dirección IP concreta:

```bash
x shodan idb <IP_address>  # p. ej.: x shodan idb 8.8.8.8
```

Si no indicas ninguna dirección IP, el programa usa automáticamente `x shodan ip` para obtener la IP externa del host actual y la consulta.

### Consulta de DNS

Usa el comando `dns` para consultar la dirección IP que corresponde a un nombre de dominio:

```bash
x shodan dns res <domain>  # p. ej.: x shodan dns res google.com
```

### Buscar en Shodan con DuckDuckGo

`x shodan` ofrece dos comandos abreviados para usar DuckDuckGo y buscar información en el sitio oficial de Shodan:

- `x shodan :|ddgo <keyword>`: Busca información relacionada en el sitio oficial de Shodan.
- `x shodan ::|ddai <keyword>`: Usa DuckDuckGo y el módulo de IA para resumir el contenido relacionado con el software de Shodan.

### Otras funciones

`x shodan` ofrece además muchas otras funciones, como:

::::ul
:::li Gestión de escaneos (scan)
Crear, gestionar y ver las tareas de escaneo de Shodan
:::

:::li Gestión de alertas de red (alert)
Crear, gestionar y ver las alertas de red
:::

:::li Análisis de tendencias (trend)
Ver el análisis mes a mes de los resultados históricos de Shodan
:::

:::li Comprobación de CVE (cve)
Comprobar si un producto concreto tiene vulnerabilidades
:::

:::li Consulta de CPE (cpe)
Obtener el diccionario CPE 2.3 a partir de los productos indicados
:::

:::li Información de geolocalización (geo)
Hacer ping o consultas DNS desde ubicaciones geográficas distintas
:::

:::li Consulta de búsqueda (query)
Ejecutar consultas de búsqueda avanzadas
:::

:::li Gestión de la cuenta (account management)
Ver el estado de la cuenta, configurar proxies, etc.
:::
::::

## Más información

Para ver más detalles sobre el uso y ejemplos, consulta el comando `x shodan --help` o visita la [documentación de x-cmd](https://x-cmd.com/) (pendiente de añadir).

::: warning
Ten en cuenta que el uso de la API de Shodan exige cumplir con sus términos de servicio y sus políticas
:::
