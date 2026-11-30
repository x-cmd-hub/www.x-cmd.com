---
url: /es/mod/codex/skill.md
---
# x codex skill

Gestionar el mecanismo de skills en Codex a nivel de usuario

## Ejemplos

Activar el skill docx de anthropics en el entorno global del usuario

```sh
x codex skill use anthropics/docx
```

Desactivar el skill docx de anthropics en el entorno global del usuario

```sh
x codex skill unuse anthropics/docx
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | Mostrar la información de índice del Skill especificado |
| [x codex skill ll](#x-codex-skill-ll) | Listar las plantillas de skill disponibles |
| [x codex skill ls](#x-codex-skill-ls) | Lista de skills activados |
| [x codex skill add](#x-codex-skill-add) | Añadir un skill al usuario o al proyecto |
| [x codex skill rm](#x-codex-skill-rm) | Eliminar un skill del usuario o del proyecto |
| [x codex skill use](#x-codex-skill-use) | Activar el Skill especificado en el entorno global del usuario |
| [x codex skill unuse](#x-codex-skill-unuse) | Desactivar el Skill especificado en el entorno global del usuario |
| [x codex skill suggest](#x-codex-skill-suggest) | Generar una lista de skills recomendados a partir de los archivos de contexto del proyecto actual. |


### x codex skill info

Mostrar la información de índice del Skill especificado


- **Uso**:

```sh
x codex skill info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar el ID del Skill |


### x codex skill ll

Listar las plantillas de skill disponibles


- **Uso**:

```sh
x codex skill ll
```

### x codex skill ls

Lista de skills activados


- **Uso**:

```sh
x codex skill ls
```

### x codex skill add

Añadir un skill al usuario o al proyecto


- **Uso**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del skill que se añadirá |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--global`, `-g` | Añadir el skill al entorno global del usuario |


### x codex skill rm

Eliminar un skill del usuario o del proyecto


- **Uso**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del skill que se eliminará |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--global`, `-g` | Eliminar el skill del entorno global del usuario |


### x codex skill use

Activar el Skill especificado en el entorno global del usuario


- **Uso**:

```sh
x codex skill use <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del skill |


### x codex skill unuse

Desactivar el Skill especificado en el entorno global del usuario


- **Uso**:

```sh
x codex skill unuse <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del skill |


### x codex skill suggest

Generar una lista de skills recomendados a partir de los archivos de contexto del proyecto actual.


- **Uso**:

```sh
x codex skill suggest
```