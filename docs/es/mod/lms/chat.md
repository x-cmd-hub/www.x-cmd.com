---
url: /es/mod/lms/chat.md
---
# x lms chat

Chatear con LM Studio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | Enviar una solicitud |


### x lms chat request

Enviar una solicitud


- **Uso**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | El contenido de los parámetros se unirá con espacios y se enviará a la IA como una pregunta |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | Controla la diversidad de los resultados generados por el modelo, con un valor mayor o igual a 0; cuanto mayor sea la temperatura, más aleatorio será el modelo |
| `--seed` |  | Controla la reproducibilidad de la tarea. Pasar la misma semilla y los mismos parámetros de la tarea debería producir los mismos resultados, aunque pueden variar en casos raros. Si no se especifica una semilla, se generará una por ti. |
| `--maxtoken` |  | Controla la longitud máxima en tokens de la respuesta del modelo |
| `--jina` |  | A través de jina reader, enviar el contenido de la página web como contexto a la IA |
| `--ddgo` |  | Enviar el contenido de búsqueda de ddgo como contexto a la IA |
| `--tldr` |  | Enviar el contenido de tldr como contexto a la IA |
| `--eval` |  | Enviar los resultados de la ejecución del comando como contexto a la IA |
| `-e` |  | Enviar el valor de la variable como contexto a la IA |
| `--file`, `-f` |  | Enviar el contenido del archivo como contexto a la IA |
| `--kv` |  | Enviar pares de clave-valor como contexto a la IA |
| `--session` |  | Especificar el valor de sesión |
| `--minion` |  | Especificar el archivo minion |
| `--history`, `-n` |  | Especificar el número de entradas del historial usadas como contexto |
| `--model` |  | Especificar el modelo de IA |
| `-p`, `--pipe` |  | Especificar que se tome el contenido de la tubería |
| `--tool`, `--allowed-tools` |  | Lista de nombres de herramientas permitidos separados por comas (p. ej. "writefile,writefile,shcmd") |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-P`, `--nopipe` | Especificar que no se tome el contenido de la tubería |
| `-c` | Confirmar antes de enviar el contenido de la solicitud a la IA |
| `--edit` | Editar el contenido de la solicitud en la terminal |
| `--question` | Contenido de la solicitud |
| `--reasoning` | Mostrar el proceso de razonamiento de la IA |
| `--no-reasoning` | No mostrar el proceso de razonamiento de la IA, activado por defecto |
| `--stream` | Usar salida en streaming, activado por defecto |
| `--no-stream` | No usar salida en streaming |
| `--require-question` | No permitir contenido de solicitud vacío |
| `--start-with-repl` | Iniciar en modo REPL antes de enviar la solicitud |
| `--end-with-repl` | Iniciar en modo REPL después de enviar la solicitud (comportamiento predeterminado en modo interactivo) |
| `--start-without-repl` | Iniciar sin modo REPL antes de enviar la solicitud |
| `--end-without-repl` | Terminar sin modo REPL después de enviar la solicitud |
| `--without-repl` | No iniciar el modo REPL |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Uso**:

```sh
x lms chat request request
```