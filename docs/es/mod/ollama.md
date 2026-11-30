---
url: /es/mod/ollama.md
---
# x ollama

El cliente de línea de comandos para Ollama, un framework de código abierto para ejecutar grandes modelos de lenguaje localmente.

## Ejemplos

IU interactiva para ver y descargar modelos remotos

```sh
x ollama la
```

Ver modelos descargados localmente

```sh
x ollama ls
```

Traducir el contenido del archivo al chino (usando alias)

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Conversación basada en contenido de Wikipedia sobre CentOS

```sh
x wkp extract CentOS | @o
```

Traducir el contenido del archivo al chino

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Instalar ollama

```sh
x ollama install
```

Descargar el modelo mistral

```sh
x ollama pull mistral
```
## Introducción



El módulo x ollama es un cliente de línea de comandos para Ollama, un marco de código abierto para desplegar grandes modelos de lenguaje localmente. Está impulsado por x-cmd y se implementa principalmente con Posix Shell, AWK y Curl.

## Uso

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--help`, `-h` | Ayuda para ollama |
| `--version`, `-v` | Mostrar información de versión |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ollama init](/es/mod/ollama/init.md) | Inicializar la configuración en modo interactivo |
| [x ollama --cfg](/es/mod/ollama/--cfg.md) | Gestionar la configuración del modelo |
| [x ollama chat](/es/mod/ollama/chat.md) | Chatear con el modelo |
| [x ollama install](/es/mod/ollama/install.md) | Instalar ollama |
| [x ollama uninstall](/es/mod/ollama/uninstall.md) | Desinstalar ollama |
| [x ollama serve](/es/mod/ollama/serve.md) | Iniciar ollama |
| [x ollama create](/es/mod/ollama/create.md) | Crear un modelo a partir de un Modelfile |
| [x ollama la](/es/mod/ollama/la.md) | IU interactiva para ver y gestionar modelos remotos |
| [x ollama show](/es/mod/ollama/show.md) | Mostrar información de un modelo |
| [x ollama run](/es/mod/ollama/run.md) | Ejecutar un modelo |
| [x ollama pull](/es/mod/ollama/pull.md) | Extraer un modelo de un registro |
| [x ollama push](/es/mod/ollama/push.md) | Enviar un modelo a un registro |
| [x ollama help](/es/mod/ollama/help.md) | Ayuda sobre cualquier comando |
| [x ollama ls](/es/mod/ollama/ls.md) | Ver modelos descargados localmente |
| [x ollama cp](/es/mod/ollama/cp.md) | Copiar un modelo |
| [x ollama rm](/es/mod/ollama/rm.md) | Eliminar un modelo |
