---
url: /es/mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) es una alternativa interactiva a SSH que admite itinerancia, conexiones intermitentes, eco local inteligente y edición de líneas.

Este módulo prioriza el uso del comando mosh local. Si no está disponible, se descargará y ejecutará mediante pixi, sin necesidad de instalación y sin afectar a su entorno ni a las dependencias del sistema (Windows aún no es compatible).

Para obtener más información sobre pixi, visite https://prefix.dev/ o ejecute `pixi --help`.

## Ejemplos

Conectarse a un servidor remoto

```sh
x mosh root@192.168.1.134
```

Seleccionar el puerto UDP 80 de Mosh

```sh
x mosh -p 80 root@192.168.1.134
```

Conectarse a un servidor remoto usando el puerto 2222

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

Equivalente al comando 'mosh -h'

```sh
x mosh -- -h
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mosh --](/es/mod/mosh/--.md) | Ejecutar directamente el comando 'mosh' |
