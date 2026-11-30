---
url: /es/mod/shodan.md
---
# x shodan

La interfaz de línea de comandos de shodan está alimentada por x-cmd


::: tip
- Obtener la clave de API de shodan: https://account.shodan.io/
- En el entorno interactivo se puede usar `x shodan init` para inicializar la configuración. La configuración se guarda localmente.
- Ejecutar el comando `x shodan --cfg key=<apikey>` para añadir una clave de acceso.
:::


## Ejemplos

Obtener información de puertos para las direcciones IP 8.8.8.8 y 1.1.1.1 en los puertos 53/dns-udp y 443/https

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Encontrar las direcciones IP de los nombres de host proporcionados google.com y facebook.com

```sh
x shodan dns res google.com facebook.com
```

Descargar información de hosts con el puerto 22

```sh
x shodan host download port:22
```

Abrir el sitio web de Shodan en un navegador y buscar información relevante sobre 8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Explorar Internet en busca de un puerto 443 y protocolo https usando Shodan

```sh
x shodan scan add --protocol https --port 443
```

Abrir el sitio web de Shodan en un navegador y buscar información relevante sobre 8.8.8.8:22

```sh
x shodan open 8.8.8.8:22
```

Usar Shodan para buscar baidu.com y filtrar los resultados por la faceta (dimensión) "80"

```sh
x shodan search --facet 80 baidu.com
```

Encontrar las direcciones IP de los nombres de host proporcionados google.com y facebook.com

```sh
x shodan dns res google.com facebook.com
```

Consultas de ping a los hosts de destino 8.8.8.8 y 4.4.4.4 desde múltiples ubicaciones geográficas

```sh
x shodan geo geoping 8.8.8.8,4.4.4.4
```

Consultas DNS al host de destino google.com desde múltiples ubicaciones geográficas

```sh
x shodan geo dns google.com
```

IU interactiva para ver los detalles de una alerta de red

```sh
x shodan alert ls
```

Mostrar datos en una tabla de terminal

```sh
x shodan alert trigger ll
```

Añadir el disparador especificado al &lt;Alert ID&gt; especificado. Este disparador vigilará el puerto 22 del host de destino 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Usar Shodan para descargar algunos datos relacionados con Apple (el archivo predeterminado es x_shodan_data.json)

```sh
x shodan download --limit 10 apple
```

Extraer información de puertos de los datos descargados y mostrar los resultados en formato CSV

```sh
x shodan host csv -f x_shodan_data.json port
```

Empresas cotizadas en EE. UU.

```sh
x shodan entitydb ls
```

Buscar información sobre GOOGL Inc. en la base de datos de red

```sh
x shodan entitydb search GOOGL
```

Obtener el número de búsquedas cada mes con el criterio de búsqueda puerto 22

```sh
x shodan trend search port:22
```

Devolver una lista de facetas que pueden usarse para obtener el desglose de los valores principales de una propiedad

```sh
x shodan trend facets
```

Buscar consultas relacionadas con 80

```sh
x shodan query search 80
```

Obtener la IP actual

```sh
x shodan ip
```

hacer ping a 8.8.8.8

```sh
x shodan ping 8.8.8.8
```
## Introducción



### Acerca de Shodan



Shodan es un motor de búsqueda, pero en lugar de buscar páginas web busca dispositivos y sistemas conectados a internet (como ordenadores, servidores, routers, webcams, semáforos, dispositivos de domótica y muchos más). Puedes pensarlo como el "Google" del internet de las cosas, pero centrado en dispositivos en lugar de sitios web.



Estas son algunas de las características clave de Shodan:


- Revela información sobre los dispositivos conectados. Shodan puede indicarte la ubicación de un dispositivo, su dirección IP, su sistema operativo, los puertos abiertos, los servicios que ejecuta e incluso quién lo ejecuta.
- Puede usarse para descubrir vulnerabilidades de seguridad. Los atacantes pueden usar Shodan para encontrar dispositivos mal configurados o con vulnerabilidades conocidas, pero los investigadores de seguridad y las empresas también pueden usarlo para identificar y corregir vulnerabilidades en sus propios sistemas.
- Ofrece información sobre las tendencias de conectividad a internet. Investigadores y empresas pueden usar Shodan para seguir la propagación de ciertos tipos de dispositivos, dónde se encuentran y cómo se usan.



Shodan ofrece una [API](https://developer.shodan.io/api) y [SDKs](https://developer.shodan.io/api/clients) en varios lenguajes, lo que lo hace ideal para seguir desarrollándolo y usándolo.



## La CLI oficial de Shodan implementada en Python



La CLI oficial de Shodan está implementada en Python y los usuarios pueden instalarla con pip siguiendo las [instrucciones oficiales de instalación](https://help.shodan.io/command-line-interface/0-installation).



x-cmd también ofrece este paquete: basta con ejecutar `x env use shodan` o `x env try shodan` para usar la versión oficial en Python de `shodan`. x-cmd prepara y gestiona automáticamente el entorno de Python necesario, así que no hace falta instalar Python por tu cuenta.



### Objetivos y ventajas de este módulo



Este módulo es una CLI de Shodan implementada con POSIX shell, awk y curl. Es ligera (no necesita entornos de ejecución de lenguajes como Python o Node), transparente y fácil de extender.



Aprovechando el rico ecosistema de módulos y paquetes de x-cmd, estamos integrando activamente este módulo con otros módulos para conseguir:


- Integración con fuentes de datos como OSV, CVE, CPE, CWE
- Generación de informes de Shodan más ricos e interactivos
- Aprovechar las capacidades de análisis y automatización de los LLM para ayudar a los usuarios a entender mejor los datos de Shodan
- Y más ...

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan alert](/es/mod/shodan/alert.md) | Gestión de alarmas |
| [x shodan dns](/es/mod/shodan/dns.md) | Ver DNS |
| [x shodan entitydb](/es/mod/shodan/entitydb.md) | Consultar información de empresas cotizadas en EE. UU. |
| [x shodan geo](/es/mod/shodan/geo.md) | Enviar pings o solicitudes DNS desde servidores en la nube ubicados en distintas regiones geográficas. |
| [x shodan trend](/es/mod/shodan/trend.md) | Shodan Trends ofrece un desglose mensual de los resultados históricos de Shodan |
| [x shodan host](/es/mod/shodan/host.md) | Ver y buscar información de dominios |
| [x shodan notifier](/es/mod/shodan/notifier.md) | Gestión de notificadores |
| [x shodan httpheader](/es/mod/shodan/httpheader.md) | Ver la información de las cabeceras de petición de la API de Shodan |
| [x shodan info](/es/mod/shodan/info.md) | Ver la información de uso de créditos de API de la cuenta actual |
| [x shodan internetdb](/es/mod/shodan/internetdb.md) | Consultar información de una dirección IP en la base de datos de red de Shodan |
| [x shodan ip](/es/mod/shodan/ip.md) | Obtener la IP actual |
| [x shodan ping](/es/mod/shodan/ping.md) | Hacer ping al host de destino desde múltiples ubicaciones geográficas |
| [x shodan open](/es/mod/shodan/open.md) | Abrir el sitio web de Shodan en un navegador y buscar información relevante |
| [x shodan --](/es/mod/shodan/--.md) | abreviatura de `x shodan host search` |
| [x shodan count](/es/mod/shodan/count.md) | abreviatura de `x shodan host count` |
| [x shodan init](/es/mod/shodan/init.md) | Inicializar la configuración cfg |
| [x shodan profile](/es/mod/shodan/profile.md) | Ver el estado de la cuenta actual |
| [x shodan stream](/es/mod/shodan/stream.md) | TODO |
| [x shodan scan](/es/mod/shodan/scan.md) | Gestión de escaneos |
| [x shodan cve](/es/mod/shodan/cve.md) | Comprobar si un producto concreto tiene una vulnerabilidad asociada |
| [x shodan cpe](/es/mod/shodan/cpe.md) | Recuperar un diccionario CPE 2.3 basado en un producto especificado |
| [x shodan query](/es/mod/shodan/query.md) | Búsqueda de consulta |
| [x shodan ddgo](/es/mod/shodan/ddgo.md) | Buscar información sobre software en el sitio oficial de shodan usando DuckDuckGo |
| [x shodan ddai](/es/mod/shodan/ddai.md) | Resumir una lista de contenidos sobre el software shodan con DuckDuckGo y el módulo de IA |
| [x shodan cfg](/es/mod/shodan/cfg.md) | usar cfg |
