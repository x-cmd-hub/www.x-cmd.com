---
url: /es/mod/docker.md
---
# x docker

Un envoltorio de los comandos nativos de Docker basado en x-cmd, que ofrece interfaces interactivas y comandos abreviados para simplificar la gestión de contenedores e imágenes y mejorar los flujos de trabajo de desarrollo y DevOps.


::: tip
El entorno interactivo tiene un alias predeterminado configurado como `alias xd='x docker'`
:::


## Ejemplos

Extraer la imagen ubuntu desde ECR

```sh
x docker ecpull ubuntu
```

Iniciar un contenedor nuevo e instalar x-cmd, pero no se modificará el archivo rc, x-cmd no se inicia de forma predeterminada, debes ejecutar `x-cmd` manualmente

```sh
x docker run -x [OPTIONS] <IMAGE>
```

Instalar x-cmd en un contenedor en ejecución y ejecutar el comando; se intentará cambiar el archivo rc

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes

```sh
xd fz
```

Extraer la imagen alpine desde ECR

```sh
x docker ecpull alpine
```

Ejecutar typeinc para poner a prueba tu velocidad y precisión de escritura

```sh
xd alp typeinc
```

Consultar la información de ASN y de enrutamiento de bing.com

```sh
xd alp asn -n bing.com
```

Canalizar la salida de ASCII como flujo YAML hacia yq ejecutándose dentro de un contenedor

```sh
x ascii --yml | xd alp yq
```

## Uso

```sh
x docker [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende el subcomando o las opciones de `docker` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker lz](/es/mod/docker/lz.md) | Gestionar contenedores, imágenes, redes y más de Docker mediante la TUI de lazydocker |
| [x docker fz](/es/mod/docker/fz.md) | Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes |
| [x docker alpine](/es/mod/docker/alpine.md) | Sandbox de aplicaciones basada en Alpine |
| [x docker ubuntu](/es/mod/docker/ubuntu.md) | Sandbox de aplicaciones basada en Ubuntu |
| [x docker kali](/es/mod/docker/kali.md) | Sandbox de aplicaciones basada en Kali |
| [x docker debian](/es/mod/docker/debian.md) | Sandbox de aplicaciones basada en Debian |
| [x docker fedora](/es/mod/docker/fedora.md) | Sandbox de aplicaciones basada en Fedora |
| [x docker daemon](/es/mod/docker/daemon.md) | Gestiona el demonio de Docker, permitiendo configurar proxies, fuentes de registro y reinicios. |
| [x docker mirror](/es/mod/docker/mirror.md) | Configurar el espejo predeterminado y extraer imágenes desde esta fuente o desde una fuente especificada |
| [x docker setup](/es/mod/docker/setup.md) | Inyectar x-cmd en un contenedor de Docker |
| [x docker refit](/es/mod/docker/refit.md) | Reconstruir la imagen de Docker especificada |
| [x docker snap](/es/mod/docker/snap.md) | Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente |
| [x docker snapx](/es/mod/docker/snapx.md) | Entrar de forma interactiva en un contenedor especificado y ejecutar un comando. |
| [x docker image](/es/mod/docker/image.md) | Gestionar imágenes |
| [x docker images](/es/mod/docker/images.md) | Listar imágenes |
| [x docker ecpull](/es/mod/docker/ecpull.md) | Extraer imágenes base de Docker desde Amazon ECR |
| [x docker container](/es/mod/docker/container.md) | Gestionar contenedores |
| [x docker ps](/es/mod/docker/ps.md) | Listar contenedores |
| [x docker run](/es/mod/docker/run.md) | Crear y ejecutar un nuevo contenedor a partir de una imagen |
| [x docker exec](/es/mod/docker/exec.md) | Ejecutar un comando en un contenedor en ejecución |
| [x docker network](/es/mod/docker/network.md) | Gestionar redes |
| [x docker info](/es/mod/docker/info.md) | Mostrar información de todo el sistema |
| [x docker init](/es/mod/docker/init.md) | Inicializar la configuración del módulo Docker mediante preguntas interactivas |
| [x docker cfg](/es/mod/docker/cfg.md) | Gestionar los archivos de configuración y las preferencias relacionadas con el módulo Docker |
| [x docker cur](/es/mod/docker/cur.md) | Gestionar los valores predeterminados de la sesión actual de Docker |
