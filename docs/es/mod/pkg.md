---
url: /es/mod/pkg.md
---
# x pkg

Gestiona todos los paquetes instalados mediante x, incluidos software, complementos e lenguajes. Admite búsqueda, instalación, vinculación, arranque de variables de entorno y recolección de basura.

## Ejemplos

Instala y despliega la versión predeterminada de node

```sh
x pkg add node
```

Lista todas las versiones de java disponibles para descargar

```sh
x pkg ls -a node
```

Enlaza simbólicamente los ejecutables shim de node v20.11.1 en el directorio bin compartido de pkg para habilitar node globalmente

```sh
x pkg link node v20.11.1
```

Elimina el paquete pkg especificado

```sh
x pkg gc node
```

Actualiza la información del paquete de software pkg

```sh
x pkg update
```

Obtén el sociality de la versión predeterminada de node

```sh
x pkg sociality get node
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pkg try](/es/mod/pkg/try.md) | Establece el paquete especificado para probarlo en el contexto de la sesión de shell actual |
| [x pkg untry](/es/mod/pkg/untry.md) | Cancela el paquete que se está probando en el entorno de la sesión de shell |
| [x pkg use](/es/mod/pkg/use.md) | Establece el paquete especificado en el entorno global para usarlo |
| [x pkg unuse](/es/mod/pkg/unuse.md) | Elimina el entorno donde el paquete especificado se ha vinculado con use |
| [x pkg upgrade](/es/mod/pkg/upgrade.md) | Actualiza la versión del paquete especificado usado en el entorno global, de forma predeterminada a la versión 'default' |
| [x pkg add](/es/mod/pkg/add.md) | Instala y despliega el paquete especificado |
| [x pkg sociality](/es/mod/pkg/sociality.md) | Establece el modo de configuración del entorno (sociality) para el paquete pkg especificado |
| [x pkg link](/es/mod/pkg/link.md) | Habilita el paquete pkg globalmente enlazando simbólicamente sus ejecutables shim en el directorio bin compartido de pkg, que ya está en el PATH global |
| [x pkg path](/es/mod/pkg/path.md) | Habilita el paquete pkg añadiendo su directorio bin al PATH del entorno actual, con efecto solo en la sesión de shell actual |
| [x pkg boot](/es/mod/pkg/boot.md) | Configura las variables de entorno necesarias para el paquete, como JAVA_HOME para java |
| [x pkg unboot](/es/mod/pkg/unboot.md) | Borra las variables de entorno que el módulo pkg ha definido para el paquete |
| [x pkg gc](/es/mod/pkg/gc.md) | Intenta reciclar los paquetes pkg |
| [x pkg update](/es/mod/pkg/update.md) | Actualiza los archivos de configuración de metadatos de todos los paquetes pkg |
| [x pkg info](/es/mod/pkg/info.md) | Muestra la información del paquete pkg |
| [x pkg which](/es/mod/pkg/which.md) | Muestra la ruta del archivo bin |
| [x pkg default_version](/es/mod/pkg/default_version.md) | Buscar la versión predeterminada de un paquete |
| [x pkg ls](/es/mod/pkg/ls.md) | Lista todo el software descargado |
| [x pkg ll](/es/mod/pkg/ll.md) | Lista todos los paquetes disponibles en los metadatos |
| [x pkg xbin](/es/mod/pkg/xbin.md) | Genera funciones envolventes para los paquetes y muestra sus rutas bin |
