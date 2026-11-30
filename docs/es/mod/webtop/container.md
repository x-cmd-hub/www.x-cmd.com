---
url: /es/mod/webtop/container.md
---
# x webtop container

Gestionar el contenedor webtop

## Ejemplos

Crear un contenedor de sistema de escritorio ubuntu-kde a partir de una imagen webtop

```sh
x webtop container run ubuntu-kde
```

Listar todos los contenedores webtop

```sh
x webtop container ps
```

Iniciar sesión en el contenedor x-webtop-40000 y abrir una sesión de bash

```sh
x webtop container bash x-webtop-40000
```

Detener el contenedor x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Eliminar forzosamente todos los contenedores webtop

```sh
x webtop container rmfa
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | Eliminar forzosamente todos los contenedores webtop |
| [x webtop container run](#x-webtop-container-run) | Crear y ejecutar un nuevo contenedor a partir de una imagen de webtop |
| [x webtop container ps](#x-webtop-container-ps) | Listar todos los contenedores de webtop |
| [x webtop container stop](#x-webtop-container-stop) | Detener el contenedor de webtop |
| [x webtop container restart](#x-webtop-container-restart) | Reiniciar el contenedor de Webtop. |
| [x webtop container start](#x-webtop-container-start) | Iniciar el contenedor de Webtop detenido. |
| [x webtop container rm](#x-webtop-container-rm) | Eliminar el contenedor de webtop |
| [x webtop container pause](#x-webtop-container-pause) | Pausar todos los procesos dentro del contenedor de webtop |
| [x webtop container unpause](#x-webtop-container-unpause) | Reanudar los procesos dentro del contenedor de webtop |
| [x webtop container bash](#x-webtop-container-bash) | Iniciar sesión en el contenedor de webtop y abrir una sesión de bash |
| [x webtop container all](#x-webtop-container-all) | Gestionar todos los contenedores de webtop con un solo clic |


### x webtop container rmfa

Eliminar forzosamente todos los contenedores webtop


- **Uso**:

```sh
x webtop container|c rmfa
```

### x webtop container run

Crear y ejecutar un nuevo contenedor a partir de una imagen de webtop


- **Ejemplos**:

Crear un contenedor de sistema de escritorio ubuntu-kde a partir de una imagen de webtop

```sh
x webtop container run ubuntu-kde
```

Crear un contenedor ubuntu-kde y establecer 007 como sufijo del contenedor

```sh
x webtop container run --name 007 ubuntu-kde
```

Crear un contenedor ubuntu-kde y establecer que use el puerto 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Uso**:

```sh
x webtop container|c run <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | imagen de webtop |


### x webtop container ps

Listar todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c ps [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Salida en formato CSV |


### x webtop container stop

Detener el contenedor de webtop


- **Ejemplos**:

Detener el contenedor llamado x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Detener el contenedor con el nombre de sufijo 40000

```sh
x webtop container stop 40000
```

Detener el contenedor con ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Detener todos los contenedores de webtop

```sh
x webtop container stop --all
```

- **Uso**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | Detener todos los contenedores de webtop |


### x webtop container stop --all

Detener todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Reiniciar el contenedor de Webtop.


- **Ejemplos**:

Reiniciar el contenedor llamado x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Reiniciar el contenedor con el nombre de sufijo 40000

```sh
x webtop container restart 40000
```

Reiniciar el contenedor con ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Uso**:

```sh
x webtop container|c restart <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |


### x webtop container start

Iniciar el contenedor de Webtop detenido.


- **Ejemplos**:

Iniciar el contenedor llamado x-webtop-40000

```sh
x webtop container start x-webtop-40000
```

Iniciar el contenedor con el nombre de sufijo 40000

```sh
x webtop container start 40000
```

Iniciar el contenedor con ID 1c574bbf68f1

```sh
x webtop container start --id 1c574bbf68f1
```

- **Uso**:

```sh
x webtop container|c start <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |


### x webtop container rm

Eliminar el contenedor de webtop


- **Ejemplos**:

Eliminar el contenedor llamado x-webtop-40000

```sh
x webtop container rm x-webtop-40000
```

Eliminar el contenedor con el nombre de sufijo 40000

```sh
x webtop container rm 40000
```

Eliminar el contenedor con ID 1c574bbf68f1

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Uso**:

```sh
x webtop container|c rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |


### x webtop container pause

Pausar todos los procesos dentro del contenedor de webtop


- **Ejemplos**:

Pausar todos los procesos dentro del contenedor x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Pausar los procesos dentro del contenedor con ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pausar todos los procesos dentro de los contenedores de webtop

```sh
x webtop container pause --all
```

- **Uso**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | contenedor |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | todos los contenedores de webtop |


### x webtop container pause --all

todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

Reanudar los procesos dentro del contenedor de webtop


- **Ejemplos**:

Reanudar todos los procesos dentro del contenedor x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Reanudar los procesos dentro del contenedor con ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Reanudar todos los procesos dentro de los contenedores de webtop

```sh
x webtop container unpause --all
```

- **Uso**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | contenedor |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | todos los contenedores de webtop |


### x webtop container unpause --all

todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

Iniciar sesión en el contenedor de webtop y abrir una sesión de bash


- **Ejemplos**:

Iniciar sesión en el contenedor x-webtop-40000 y abrir una sesión de bash

```sh
x webtop container bash x-webtop-40000
```

- **Uso**:

```sh
x webtop container|c bash <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |


### x webtop container all

Gestionar todos los contenedores de webtop con un solo clic


- **Ejemplos**:

Detener todos los contenedores de webtop

```sh
x webtop container all stop
```

Reiniciar todos los contenedores de webtop

```sh
x webtop container all restart
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | Detener todos los procesos dentro de los contenedores de webtop |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | Reanudar todos los procesos dentro de cada contenedor de webtop |
| [x webtop container all start](#x-webtop-container-all-start) | Iniciar todos los contenedores de webtop |
| [x webtop container all restart](#x-webtop-container-all-restart) | Reiniciar todos los contenedores de webtop |
| [x webtop container all stop](#x-webtop-container-all-stop) | Detener todos los contenedores de webtop |


### x webtop container all pause

Detener todos los procesos dentro de los contenedores de webtop


- **Uso**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

Reanudar todos los procesos dentro de cada contenedor de webtop


- **Uso**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

Iniciar todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c all start
```

### x webtop container all restart

Reiniciar todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

Detener todos los contenedores de webtop


- **Uso**:

```sh
x webtop container|c all stop
```