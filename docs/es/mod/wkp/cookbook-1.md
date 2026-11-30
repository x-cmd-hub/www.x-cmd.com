---
url: /es/mod/wkp/cookbook-1.md
---

# x wkp - Búsqueda en Wikipedia y extracción de información

El módulo `x wkp` ofrece un conjunto de comandos cómodos para buscar en Wikipedia y extraer información. Admite varios métodos de búsqueda y formatos de salida, y permite usar proxies y endpoints de API propios.

## Configuración inicial

Antes de usarlo por primera vez, conviene ejecutar el comando `init` para hacer la configuración inicial de forma interactiva:

```bash
x wkp init
```

Este comando te guía para configurar el proxy de red (opcional) y el endpoint de la API (opcional). También puedes usar el comando `--cfg` para configurarlo a mano:

```bash
# Establecer el proxy
x wkp --cfg proxy=http://your_proxy:port

# Establecer el endpoint de la API (opcional)
x wkp --cfg endpoint=https://your_api_endpoint
```

Ver la configuración actual de la sesión:

```bash
x wkp --cfg cat
```

Limpiar la configuración actual de la sesión y restaurar los valores por defecto:

```bash
x wkp --cfg clear
```

## Buscar páginas de Wikipedia

Usa el comando `search` para buscar páginas de Wikipedia por su título:

```bash
x wkp search OpenAI
```

Este comando muestra los resultados de búsqueda en formato de texto por defecto. Puedes usar los parámetros `-j` o `-y` para obtener la salida en JSON o YAML:

```bash
# Salida en formato JSON
x wkp search -j OpenAI

# Salida en formato YAML
x wkp search -y OpenAI

# Salida en formato CSV
x wkp search --csv OpenAI

# Ver con una interfaz interactiva
x wkp search --app OpenAI
```

## Obtener extractos de páginas

Usa el comando `extract` para obtener extractos de las páginas de Wikipedia que indiques:

```bash
x wkp extract OpenAI
```

También puedes usar los parámetros `-j` o `-y` para cambiar el formato de salida:

```bash
# Salida en formato JSON
x wkp extract -j OpenAI

# Salida en formato YAML
x wkp extract -y OpenAI
```

## Obtener sugerencias de búsqueda

Usa el comando `suggest` para obtener las sugerencias de búsqueda de Wikipedia:

```bash
x wkp suggest OpenAI
```

## Usar la búsqueda de DuckDuckGo

Usa el comando `ddgo` para combinar DuckDuckGo con la búsqueda de Wikipedia:

```bash
x wkp ddgo: OpenAI
```

Esto usa DuckDuckGo para buscar información de Wikipedia relacionada con "OpenAI".

## Abrir páginas de Wikipedia

Usa el comando `open` para abrir la página de Wikipedia encontrada en tu navegador por defecto:

```bash
x wkp open OpenAI
```

## Búsqueda rápida y extracción

Usa el comando `hop` para buscar rápido por títulos de página y mostrar el extracto del primer resultado:

```bash
x wkp hop OpenAI
```

## Gestión de los valores por defecto de la sesión

Usa el comando `--cur` para gestionar los valores por defecto de la sesión actual:

```bash
# Establecer el proxy
x wkp --cur set proxy=http://your_proxy:port

# Establecer el endpoint de la API (opcional)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp admite varios formatos de salida: texto, JSON, YAML, CSV y una interfaz interactiva
:::

## Resumen

El módulo `x wkp` ofrece un conjunto de herramientas potente para interactuar con Wikipedia. Con comandos flexibles y opciones de configuración, puedes buscar, extraer y navegar por la información de Wikipedia sin esfuerzo. Visita nuestra página de inicio para más información: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
