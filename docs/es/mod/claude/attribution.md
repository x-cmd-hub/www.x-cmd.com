---
url: /es/mod/claude/attribution.md
---
# x claude attribution

Gestionar la configuración de atribución de contenido generado por IA

## Ejemplos

Establece el mensaje de atribución de IA predeterminado

```sh
x claude attr use
```

Establecer la atribución predeterminada en el mensaje Co-Authored-By especificado

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

Establecer globalmente el mensaje de atribución de IA

```sh
x claude attr use -g
```

Mostrar la configuración de atribución actual

```sh
x claude attr cat
```

Mostrar la configuración de atribución global

```sh
x claude attr cat -g
```

Eliminar la configuración de atribución

```sh
x claude attr rm
```

Elimina la configuración global de atribución

```sh
x claude attr rm -g
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | Establecer el mensaje de atribución de commit |
| [x claude attribution rm](#x-claude-attribution-rm) | Eliminar la configuración de atribución de commit |
| [x claude attribution cat](#x-claude-attribution-cat) | Mostrar el archivo de configuración de atribución actual |


### x claude attribution use

Establecer el mensaje de atribución de commit


- **Uso**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Especificar el nombre del coautor |
| `--msg` |  |  |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-g`, `--global` | Establecer la atribución en el entorno de usuario global |


### x claude attribution rm

Eliminar la configuración de atribución de commit


- **Uso**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-g`, `--global` | Eliminar la atribución del entorno global del usuario |


### x claude attribution cat

Mostrar el archivo de configuración de atribución actual


- **Uso**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-g`, `--global` | Mostrar la atribución del entorno global de usuario |
