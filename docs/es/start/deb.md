---
url: /es/start/deb.md
---

# Proceso de compilación de paquetes DEB de x-cmd

Para que la comunidad de Debian y quienes revisan el paquete (Maintainers / Sponsors) entiendan mejor el estado actual del empaquetado de `x-cmd`, aquí está el flujo de trabajo completo que seguimos para compilar paquetes `.deb` independientes y distribuibles.

Dado que `x-cmd` es una herramienta escrita únicamente en Shell, actualmente adoptamos un método de compilación directa basado en `dpkg-deb`. Este proceso se usa principalmente para ofrecer paquetes de instalación binarios estandarizados a los usuarios desde nuestro sitio web oficial.

Estos son los pasos detallados de la compilación:

### 1. Preparar el código fuente y el directorio de compilación

Primero obtenemos el último paquete de código fuente de `x-cmd`. En el entorno de compilación creamos un directorio raíz de compilación dedicado y seguimos estrictamente el Linux Filesystem Hierarchy Standard (FHS) para establecer la estructura de directorios correspondiente (como `usr/bin/`), y luego colocamos los scripts de Shell principales y los recursos relacionados en las rutas de destino adecuadas.

### 2. Configurar los metadatos principales (`DEBIAN/control`)

En el directorio raíz de compilación creamos el directorio `DEBIAN` y escribimos el archivo `control`, que es el más crítico. Este archivo declara con detalle la información básica de `x-cmd`, entre ella:

* **Package**: nombre del paquete y número de versión.
* **Architecture**: dado que los scripts son Shell puro y multiplataforma, la arquitectura se establece como `all`.
* **Depends**: declara de forma estricta las dependencias de ejecución necesarias (como `bash` y las herramientas del sistema requeridas) para que la resolución de dependencias funcione bien al instalarlo mediante APT.

### 3. Configurar los scripts de ciclo de vida (`DEBIAN/postinst` y `postrm`)

Para que la instalación y la desinstalación sean fluidas, escribimos los scripts de hook correspondientes:

* **`postinst`**: se ejecuta tras extraer el paquete y sirve para inicializar variables de entorno o configurar los permisos necesarios.
* **`postrm`**: se encarga de devolver el entorno del sistema a su estado original durante la desinstalación y de limpiar la configuración residual que ya no se usa.

### 4. Añadir los archivos estándar (`DEBIAN/changelog` y `copyright`)

Somos conscientes de la importancia del cumplimiento de las licencias de código abierto y del control de versiones. Por eso, en el directorio `DEBIAN/` mantenemos a la vez:

* **`changelog`**: registra el historial de versiones y los cambios principales.
* **`copyright`**: declara de forma clara la licencia de código abierto de `x-cmd` y la titularidad del copyright del código, asegurando el cumplimiento de los estándares básicos de la comunidad de código abierto.

### 5. Ejecutar una compilación segura (`dpkg-deb`)

Cuando todos los archivos y metadatos están listos, usamos el siguiente comando para el empaquetado final:

```bash
dpkg-deb --root-owner-group --build x-cmd
```

### 6. Ejecutar una autocomprobación de cumplimiento (`lintian`)

Una vez generado el paquete binario final, lo analizamos de forma rutinaria con la herramienta oficial de inspección de calidad de Debian:

```bash
lintian x-cmd.deb
```

Corregimos iterativamente las advertencias y los errores que muestra `lintian` para que la estructura y la sintaxis del paquete cumplan los estándares.
