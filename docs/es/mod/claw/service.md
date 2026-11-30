---
url: /es/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

Gestionar el servicio en segundo plano de x claw


::: tip Las operaciones del servicio también se pueden invocar directamente con x claw start/stop/restart/status/log.
Use install/uninstall para registrar o eliminar las entradas del servicio de inicio.
:::


## Ejemplos

Ejemplo: iniciar el servicio en segundo plano de claw

```sh
x claw service start
```

Ejemplo: registrar claw como servicio de inicio

```sh
x claw service install
```

Ejemplo: eliminar claw de los servicios de inicio

```sh
x claw service uninstall
```

Ejemplo: consultar el estado del servicio de claw

```sh
x claw service status
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | Iniciar el servicio en segundo plano de x claw |
| [x claw service stop](#x-claw-service-stop) | Detener el servicio en segundo plano de x claw |
| [x claw service restart](#x-claw-service-restart) | Reiniciar el servicio en segundo plano de x claw |
| [x claw service status](#x-claw-service-status) | Mostrar el estado del servicio x claw |
| [x claw service log](#x-claw-service-log) | Mostrar los registros del servicio x claw |
| [x claw service install](#x-claw-service-install) | Registrar x claw como servicio de inicio |
| [x claw service uninstall](#x-claw-service-uninstall) | Eliminar x claw de los servicios de inicio |


### x claw service start

Iniciar el servicio en segundo plano de x claw



::: tip Inicia solo el demonio x-claw-service; no se conecta ninguna plataforma de mensajería automáticamente.
Tras el inicio, conecta una plataforma con `x claw connect <im>`, por ejemplo:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    Si existen chats de mensajería activos, el latido del servicio los mantendrá conectados.



    De lo contrario, se registrará una plataforma lista recomendada.
:::


- **Ejemplos**:

Escenario: Iniciar el servicio en segundo plano de claw

```sh
x claw start
```

Escenario: Conectar WeChat manualmente después de iniciar el servicio

```sh
x claw connect weixin
```

Escenario: Conectar manualmente todos los grupos de Feishu después de iniciar el servicio

```sh
x claw connect feishu:groups
```

- **Uso**:

```sh
x claw service start
```

### x claw service stop

Detener el servicio en segundo plano de x claw



::: tip
Detenga el servicio en segundo plano de X-Claw y el worker de latido. Para desconectar las plataformas IM, use `x claw disconnect`.
:::


- **Ejemplos**:

Escenario: Detener por completo el servicio en segundo plano de claw y el worker de latido

```sh
x claw stop
```

- **Uso**:

```sh
x claw service stop
```

### x claw service restart

Reiniciar el servicio en segundo plano de x claw



::: tip Reinicie el demonio x-claw-service y restaure todas las conexiones IM activas.
Si no hay ningún chat de IM activo, no se conectará ninguna plataforma automáticamente.

Use `x claw connect <im>` / `x claw disconnect <im>` para gestionar las conexiones.
:::


- **Ejemplos**:

Escenario: reiniciar el servicio y restaurar las conexiones IM activas

```sh
x claw restart
```

Escenario: reiniciar la puerta de enlace tras cambios de configuración

```sh
x claw restart
```

- **Uso**:

```sh
x claw service restart
```

### x claw service status

Mostrar el estado del servicio x claw



::: tip De forma predeterminada se genera un formato de bloques legible por personas con Overview / Heartbeat / IM Connections / Cron Jobs.
Usa `x claw status --yaml` para obtener una salida legible por máquina.
:::


- **Ejemplos**:

Escenario: Comprobar rápidamente si la puerta de enlace está activa y revisar las conexiones de mensajería y el estado del Agente

```sh
x claw status
```

Escenario: Generar YAML para que lo analice un script

```sh
x claw status --yaml
```

- **Uso**:

```sh
x claw service status [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yaml` | Generar YAML legible por máquina (igual que el comportamiento anterior de x claw status) |


### x claw service log

Mostrar los registros del servicio x claw



::: tip Los registros incluyen el procesamiento de mensajes y las marcas de latido de todas las plataformas IM.
De forma predeterminada se muestran las últimas 50 entradas de registro y luego se sigue la salida en vivo.

Se admiten entradas de varias líneas (p. ej., salida del Agente).

Los registros de depuración `D|claw:` están ocultos de forma predeterminada; usa --debug para mostrarlos.

Los registros de latido llevan el prefijo [HB] para facilitar su identificación.
:::


- **Ejemplos**:

Escenario: Ver las últimas 50 entradas de registro en tiempo real para diagnosticar problemas recientes de procesamiento de mensajes o de latido

```sh
x claw log
```

Escenario: Ver los registros de los últimos 30 minutos

```sh
x claw log --since 30m
```

Escenario: Ver las últimas 100 entradas de registro

```sh
x claw log --last 100
```

Escenario: Ver el historial completo de registros

```sh
x claw log --all
```

Escenario: Ver los registros completos, incluida la información de depuración de claw

```sh
x claw log --debug
```

- **Uso**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--since` |  | Mostrar los registros desde el momento indicado |
| `--last` |  | Mostrar solo las últimas N entradas de registro de primer nivel |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all` | Emitir el historial completo (de forma predeterminada se muestran las últimas 50 entradas) |
| `--debug` | Mostrar los registros de depuración del módulo claw (ocultos de forma predeterminada) |


### x claw service install

Registrar x claw como servicio de inicio



::: tip Si el servicio no está en ejecución, se iniciará antes del registro.
Tras el registro, claw se iniciará automáticamente al arrancar el sistema.
:::


- **Ejemplos**:

Ejemplo: registrar claw como servicio de inicio

```sh
x claw service install
```

Ejemplo: habilitar el inicio automático tras el despliegue

```sh
x claw service install
```

- **Uso**:

```sh
x claw service install
```

### x claw service uninstall

Eliminar x claw de los servicios de inicio



::: tip
El servicio ya no se iniciará automáticamente al arrancar, pero no se detendrá un servicio en ejecución.
:::


- **Ejemplos**:

Ejemplo: eliminar claw de los servicios de inicio

```sh
x claw service uninstall
```

Ejemplo: limpiar las entradas de inicio antes de desinstalar

```sh
x claw service uninstall
```

- **Uso**:

```sh
x claw service uninstall
```