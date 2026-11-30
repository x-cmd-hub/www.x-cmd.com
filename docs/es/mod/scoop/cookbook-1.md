---
url: /es/mod/scoop/cookbook-1.md
---

# x scoop - Experiencia de uso mejorada de Scoop

## Introducción

`x scoop` es una herramienta mejorada de gestión de paquetes para Windows basada en Scoop. Scoop ya de por sí es un gestor de paquetes potente, parecido a apt o yum en Linux, pero `x scoop` lo mejora para que resulte más amigable y eficiente.

## Funciones clave

::::ul
:::li Descarga automática
`x scoop` simplifica los procesos de instalación, actualización y desinstalación de Scoop sin necesidad de cambiar de terminal
:::

:::li Aumento de la eficiencia
Integra `scoop-search`, lo que mejora notablemente la velocidad de búsqueda de software y hace la experiencia de uso mucho más agradable
:::

:::li Configuración de espejos
Configura con un clic espejos nacionales (por ejemplo, Gitee) para acelerar la velocidad de descarga, especialmente útil para los usuarios de China continental
:::

:::li Finalización potente
Ofrece una finalización de comandos inteligente para escribir los comandos más rápido
:::

:::li Soporte de proxy
Permite configurar y usar proxies de red con facilidad para saltarte las restricciones de la red
:::

:::li Extensiones multifunción
Ofrece una gran variedad de subcomandos, como `x scoop qs` (búsqueda rápida), `x scoop ls` (listar las apps instaladas), `x scoop config` (gestión de la configuración), etc.
:::

:::li Integración con la búsqueda de DuckDuckGo
Busca de forma cómoda en DuckDuckGo material relacionado con Scoop
:::

:::li Búsqueda asistida por IA
Se combina con el módulo de IA para resumir y filtrar los resultados de búsqueda, y así ofrecer información más precisa
:::
::::

## Inicio rápido

### Instalación

Primero necesitas instalar Scoop. Para las instrucciones concretas de instalación, consulta la documentación oficial de Scoop. Una vez instalado, ya puedes empezar a usar `x scoop`.

### Uso básico

Estos son algunos comandos de `x scoop` de uso habitual:

::::ul
:::li Instalar software
`x scoop install <package>` p. ej.: `x scoop install 7zip`
:::

:::li Actualizar software
`x scoop update <package>` o `x scoop update` para actualizar todo el software
:::

:::li Desinstalar software
`x scoop uninstall <package>`
:::

:::li Listar el software instalado
`x scoop ls` o `x scoop list`
:::

:::li Buscar software
`x scoop search <keyword>` o el más rápido `x scoop qs <keyword>`
:::

:::li Ver la información de un software
`x scoop info <package>`
:::

:::li Listar todo el software instalable
`x scoop la`
:::

:::li Gestionar espejos
`x scoop mirror set gitee` (establecer el espejo de Gitee)
:::

:::li Configurar un proxy
`x scoop config proxy http://your_proxy:port`
:::

:::li Activar o desactivar aria2
`x scoop aria2 enable`/`x scoop aria2 disable`
:::

:::li Usar la búsqueda de DuckDuckGo
`x scoop : <keyword>` (p. ej.: `x scoop : 7zip`)
:::

:::li Usar la búsqueda asistida por IA
`x scoop :: <keyword>` (p. ej.: `x scoop :: bucket`)
:::
::::

### Uso avanzado

#### Uso de archivos de configuración

`x scoop` admite archivos de configuración. Puedes gestionarlos con el comando `x scoop config`, por ejemplo para definir proxies, espejos y demás ajustes.

#### Uso de distintos buckets

Scoop admite varios buckets (fuentes de software). Puedes añadir nuevos buckets con `x scoop bucket add <bucket>` y luego instalar software desde el bucket nuevo. Por ejemplo: `x scoop bucket add extras`

#### Ejecutar comandos nativos de Scoop

Si necesitas ejecutar comandos nativos de Scoop, puedes usar `x scoop -- <scoop command>`. Por ejemplo: `x scoop -- bucket list`

## Ejemplos

::::ul
:::li Instalar 7zip usando el espejo de Gitee
```bash
x scoop mirror set gitee
x scoop install 7zip
```
:::

:::li Instalar software usando un proxy
```bash
x scoop config proxy http://127.0.0.1:1080
x scoop install git
```
:::

:::li Búsqueda rápida de VSCode
```bash
x scoop qs vscode
```
:::

:::li Buscar buckets de Scoop con DuckDuckGo
```bash
x scoop : bucket
```
:::

:::li Resumir con IA la información de los buckets de Scoop
```bash
x scoop :: bucket
```
:::
::::

## Resumen

`x scoop` simplifica en gran medida el uso de Scoop y aporta muchas funciones adicionales que mejoran la eficiencia y la experiencia de uso. Tanto si acabas de empezar como si ya tienes mucha práctica, esta herramienta te será útil. Para más información, visita el [sitio web oficial de x-cmd](https://x-cmd.com).
