---
url: /es/mod/termux/cookbook-2.md
---

# Monta un entorno de desarrollo Linux portable con Termux
## Termux + PRoot: ejecutar un subsistema Linux en el móvil
Con Termux y la herramienta `proot-distro` puedes ejecutar varias distribuciones Linux habituales (Ubuntu, Debian, Alpine, etc.) sobre Android. Así obtienes un entorno Linux bastante completo sin necesidad de privilegios de root. Gracias a la tecnología PRoot, que simula `chroot`, estas distribuciones se ejecutan en el espacio de usuario y ofrecen cierto grado de aislamiento y portabilidad.

Para reducir la complejidad de la operación, `x-cmd` encapsula los procesos de instalación, arranque y gestión. Así puedes desplegar subsistemas Linux con comandos más sencillos.

---
## ¿Qué es proot-distro?

`proot-distro` es la herramienta de gestión de subsistemas Linux recomendada para Termux. Usa principalmente la tecnología **PRoot** para crear un entorno de contenedor Linux en modo usuario, apta para dispositivos sin acceso root.

### Características:
- **Compatibilidad con varias distribuciones**: Ubuntu, Debian, Fedora, Alpine y otras.
- **Aislamiento del sistema de archivos**: cada distribución posee su propio directorio raíz independiente.
- **Ejecución en el espacio de usuario**: no afecta al sistema Android en sí y no requiere modificar las particiones del sistema.
- **Gestión sencilla**: todos los datos de las distribuciones residen en el directorio de usuario de Termux, lo que facilita migrarlos y limpiarlos.

### x-cmd mejora la experiencia con proot-distro
`x-cmd` ofrece comandos encapsulados como `m pd` (para gestionar las distribuciones) y `m prun` (para ejecutar una distribución), lo que hace más intuitiva la interacción con los subsistemas Linux.

- Instalación o eliminación de distribuciones con una sola orden.
- Configuración automática de espejos locales (cuando están disponibles).
- Estructura de comandos simplificada y una experiencia unificada.

> En Termux, `x-cmd` proporciona por defecto el comando `m` como alias de `x termux`, lo que facilita las llamadas rápidas. Todos los ejemplos de comandos siguientes usan `m` como prefijo.

**Ejemplo: instalar y ejecutar Ubuntu**
```bash
curl https://get.x-cmd.com | sh
m ubu  # Instala y arranca el subsistema Ubuntu
```
**Arrancar otros entornos Linux**
```bash
m alp   # Arranca Alpine
m fed   # Arranca Fedora
```

## Explicación de los comandos clave: la serie `m pd`

`m pd` es la abreviatura de `x termux pd` y actúa como punto de entrada para gestionar proot-distro. Admite funciones como ver, instalar y eliminar distribuciones:
1. Ver la lista de distribuciones Linux admitidas.
```bash
m pd ls
```
2. Instalar el subsistema Debian.
```bash
m pd install debian
```
3. Eliminar el subsistema Ubuntu (es decir, limpiar el rootfs descargado y la configuración del entorno).
```bash
m pd remove ubuntu
```
> Puedes pensar en esto como un "gestor de paquetes" que, en lugar de paquetes individuales, gestiona distribuciones completas.

---
## Aceleración de espejos de proot-distro para la región de China

Dado que algunos espejos de proot-distro están alojados en plataformas del extranjero como GitHub, el acceso desde China puede ser lento. Para remediar esto, x-cmd ha implementado lo siguiente:
```bash
# Usa el subcomando `cnpatch` para acelerar la descarga en la región de China
m pd cnpatch
```
1. **Alojamiento de espejos**: x-cmd mantiene un espejo de `proot-distro` en Codeberg.
2. **Descargas optimizadas**: como proot-distro no incluye un mecanismo para cambiar de origen, x-cmd copia y modifica el script de proot-distro en tiempo de ejecución. Así las descargas salen de **Codeberg** y, al mismo tiempo, se usa `aria2` para que las descargas se puedan reanudar y mantener la calidad.

---
## Acceso a archivos: ¿cómo compartir datos?
`proot-distro` monta automáticamente los siguientes directorios:
* `~/storage`: almacenamiento externo de Android autorizado por Termux (por ejemplo, Downloads, Pictures, DCIM, etc.)
* `~`: tu directorio home de Termux

Esto te permite manipular directamente los archivos del móvil desde dentro de la distribución. Por ejemplo:
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
Así puedes editar desde Ubuntu los archivos descargados en el teléfono, o incluso usar `python` para procesar fotos, `ffmpeg` para recodificar vídeos o `awk` para tratar datos de registro.

## Resumen: una cadena de herramientas práctica para ampliar Termux
Al combinar Termux con los comandos encapsulados que ofrece x-cmd, puedes desplegar y ejecutar rápidamente varios subsistemas Linux en dispositivos Android. Esta configuración sirve para desarrollo móvil, operaciones remotas, aprendizaje y pruebas. Todo el proceso no depende de privilegios de root y el flujo de configuración queda simplificado, así que resulta ideal para quien necesita un entorno de terminal funcional.
