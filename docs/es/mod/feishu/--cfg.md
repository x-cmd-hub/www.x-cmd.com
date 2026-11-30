---
url: /es/mod/feishu/--cfg.md
---
# x feishu --cfg

Gestionar la configuración de Feishu


::: info
Instrucciones para obtener la URL del webhook del bot de grupo de Feishu: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## Ejemplos

Configurar la URL del webhook para la inicialización predeterminada

```sh
x feishu --cfg webhook=<webhook_url>
```

## Uso

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | `webhook=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | Configurar los ajustes de Feishu |
| [x feishu --cfg get](#x-feishu-cfg-get) | Mostrar la configuración de Feishu |


### x feishu --cfg set

Configurar los ajustes de Feishu


- **Uso**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | `webhook=` |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | URL del webhook |


### x feishu --cfg set webhook=

URL del webhook


- **Uso**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

Mostrar la configuración de Feishu


- **Uso**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Clave de configuración. Vacío muestra todas<br>`webhook` |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
