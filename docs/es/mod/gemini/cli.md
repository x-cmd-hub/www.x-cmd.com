---
url: /es/mod/gemini/cli.md
---
# x gemini cli

Usar la CLI de Gemini publicada oficialmente por Google


::: tip
CLI de Gemini: https://github.com/google-gemini/gemini-cli
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | Gestionar el mecanismo de skills en la CLI de Gemini a nivel de usuario |


### x gemini cli skill

Gestionar el mecanismo de skills en la CLI de Gemini a nivel de usuario


- **Ejemplos**:

Habilitar el skill docx de anthropics en el entorno de usuario global

```sh
x gemini cli skill use anthropics/docx
```

Deshabilitar el skill docx de anthropics en el entorno de usuario global

```sh
x gemini cli skill unuse anthropics/docx
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | Mostrar la información del índice del Skill especificado |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | Listar las plantillas de skills disponibles |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | Lista de skills activados |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | Agregar un skill al usuario o proyecto |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | Eliminar un skill del usuario o proyecto |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | Habilitar el Skill especificado en el entorno de usuario global |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | Deshabilitar el Skill especificado en el entorno de usuario global |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | Generar una lista de skills recomendados según los archivos de contexto del proyecto actual |


### x gemini cli skill info

Mostrar la información del índice del Skill especificado


- **Uso**:

```sh
x gemini cli skill info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar el ID del Skill |


### x gemini cli skill ll

Listar las plantillas de skills disponibles


- **Uso**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

Lista de skills activados


- **Uso**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

Agregar un skill al usuario o proyecto


- **Uso**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del skill que se agregará |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--global`, `-g` | Agregar el skill al entorno de usuario global |


### x gemini cli skill rm

Eliminar un skill del usuario o proyecto


- **Uso**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del skill que se eliminará |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--global`, `-g` | Eliminar el skill del entorno de usuario global |


### x gemini cli skill use

Habilitar el Skill especificado en el entorno de usuario global


- **Uso**:

```sh
x gemini cli skill use <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del Skill |


### x gemini cli skill unuse

Deshabilitar el Skill especificado en el entorno de usuario global


- **Uso**:

```sh
x gemini cli skill unuse <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del Skill |


### x gemini cli skill suggest

Generar una lista de skills recomendados según los archivos de contexto del proyecto actual


- **Uso**:

```sh
x gemini cli skill suggest
```