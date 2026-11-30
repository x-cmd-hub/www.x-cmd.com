---
url: /es/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

Gestión de tareas programadas (envuelve x cron)


::: tip 'x claw cron' envuelve a 'x cron'.
Todos los subcomandos excepto 'add' se pasan directamente.

'add' realiza una validación básica: avisa si el comando no empieza por 'x claw agentrequest'.

El espacio de nombres se gestiona internamente; NO intentes sobrescribirlo.
:::

::: tip
Antes de añadir tu primera tarea, confirma la zona horaria del usuario y usa el subcomando tz si hace falta.
:::


## Ejemplos

Ejemplo: Enviar el informe matutino por WeChat todos los días a las 9 (el mensaje incluye Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Ejemplo: Establecer la zona horaria en UTC+8 (CST-8)

```sh
x claw cron tz CST-8
```

Ejemplo: Ejecutar cada día a las 2 un script de copia de seguridad generado por un Agente

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Ejemplo: Enviar cada día a las 8 la previsión del tiempo de Baiyun, Guangzhou

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Ejemplo: Eliminar la tarea morning-report

```sh
x claw cron rm --name "morning-report"
```

Ejemplo: Listar todas las tareas programadas

```sh
x claw cron ls
```

Ejemplo: Comprobar si la expresión coincide con la hora actual

```sh
x claw cron match "0 9 * * *"
```

Ejemplo: Ejecutar inmediatamente la tarea morning-report

```sh
x claw cron exec --name "morning-report"
```

Ejemplo: Establecer la zona horaria en Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | Añade una tarea programada. El 2.º argumento DEBE ser una cadena de comando ejecutable. |
| [x claw cron rm](#x-claw-cron-rm) | Eliminar una tarea programada |
| [x claw cron ls](#x-claw-cron-ls) | Listar todas las tareas |
| [x claw cron match](#x-claw-cron-match) | Comprobar si una hora dada coincide con una expresión cron |
| [x claw cron run](#x-claw-cron-run) | Ejecutar el demonio cron en primer plano |
| [x claw cron exec](#x-claw-cron-exec) | Ejecutar directamente el comando de una tarea (ignorar la programación, para probar) |
| [x claw cron tz](#x-claw-cron-tz) | Establecer o mostrar la zona horaria |
| [x claw cron history](#x-claw-cron-history) | Ver los detalles de ejecución de la tarea (sin marca de tiempo se muestra la última ejecución) |


### x claw cron add

Añade una tarea programada. El 2.º argumento DEBE ser una cadena de comando ejecutable.



::: tip El 2.º argumento (comando) DEBE ser una cadena ejecutable, no un comando interactivo de TTY.
Para notificar al usuario o lanzar un Agente de IA: usa 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''.

&lt;msg&gt; llega a un Agente NUEVO con CERO memoria, por lo que DEBE incluir: Goal, Tools, Steps, Output y Delivery.

Para tareas independientes (sin Agente/mensaje): usa cualquier comando ejecutable, p. ej. 'bash /path/to/agent-generated-backup.sh'.
:::

::: tip
Antes de añadir tu primera tarea, confirma la zona horaria del usuario y usa el subcomando tz si hace falta.
:::


- **Ejemplos**:

Ejemplo: Enviar el informe matutino por WeChat todos los días a las 9 (el mensaje incluye Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Ejemplo: Ejecutar cada día a las 2 un script de copia de seguridad generado por un Agente

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Ejemplo: Enviar cada día a las 8 la previsión del tiempo de Baiyun, Guangzhou

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **Uso**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Expresión cron (p. ej. '0 9 * * *') |
| `#2` | Comando a ejecutar. Normalmente 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"',
para lanzar un Agente de IA y notificar al usuario. Si no se necesita Agente/mensaje, debe ser un comando ejecutable (no interactivo).
 |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--name` | Nombre de la tarea (debe ser único) |
| `--desc` | Descripción de la tarea |
| `--once` | Ejecutar una vez y eliminar automáticamente tras la ejecución |


### x claw cron rm

Eliminar una tarea programada


- **Ejemplos**:

Ejemplo: Eliminar la tarea morning-report

```sh
x claw cron rm --name "morning-report"
```

- **Uso**:

```sh
x claw cron rm [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--name` | Nombre de la tarea |


### x claw cron ls

Listar todas las tareas


- **Ejemplos**:

Ejemplo: Listar todas las tareas programadas

```sh
x claw cron ls
```

- **Uso**:

```sh
x claw cron ls
```

### x claw cron match

Comprobar si una hora dada coincide con una expresión cron


- **Ejemplos**:

Ejemplo: Comprobar si la expresión coincide con la hora actual

```sh
x claw cron match "0 9 * * *"
```

- **Uso**:

```sh
x claw cron match
```

### x claw cron run

Ejecutar el demonio cron en primer plano


- **Ejemplos**:

Ejemplo: Iniciar el demonio cron en primer plano

```sh
x claw cron run
```

- **Uso**:

```sh
x claw cron run
```

### x claw cron exec

Ejecutar directamente el comando de una tarea (ignorar la programación, para probar)


- **Ejemplos**:

Ejemplo: Ejecutar inmediatamente la tarea morning-report

```sh
x claw cron exec --name "morning-report"
```

- **Uso**:

```sh
x claw cron exec [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--name` | Nombre de la tarea |


### x claw cron tz

Establecer o mostrar la zona horaria


- **Ejemplos**:

Ejemplo: Establecer la zona horaria en Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

- **Uso**:

```sh
x claw cron tz
```

### x claw cron history

Ver los detalles de ejecución de la tarea (sin marca de tiempo se muestra la última ejecución)


- **Ejemplos**:

Ejemplo: Ver los detalles de la última ejecución de la tarea morning-report

```sh
x claw cron history morning-report
```

Ejemplo: Ver los detalles de ejecución de morning-report en la marca de tiempo indicada

```sh
x claw cron history morning-report 1752300000
```

- **Uso**:

```sh
x claw cron history <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la tarea |
| `#2` | Marca de tiempo de ejecución (epoch unix), omitirla para mostrar la última ejecución |
