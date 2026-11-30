---
url: /es/mod/claude/skill.md
---
# x claude skill

Gestionar habilidades de Claude

## Ejemplos

Listar las plantillas de skill disponibles

```sh
x claude skill ll
```

Listar los skills en los directorios de usuario y de proyecto

```sh
x claude skill ls
```

Añadir el skill docx de anthropics al entorno del proyecto actual

```sh
x claude skill add anthropics/docx
```

Habilitar la habilidad docx de anthropics en el entorno global de usuario

```sh
x claude skill use anthropics/docx
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | Mostrar la información de índice del Skill especificado |
| [x claude skill ll](#x-claude-skill-ll) | Listar las plantillas de skill disponibles |
| [x claude skill ls](#x-claude-skill-ls) | Listar todas las habilidades disponibles en el ámbito de usuario y de proyecto |
| [x claude skill add](#x-claude-skill-add) | Añade una skill al usuario o al proyecto |
| [x claude skill rm](#x-claude-skill-rm) | Eliminar un skill del usuario o del proyecto |
| [x claude skill use](#x-claude-skill-use) | Habilita la skill especificada en el entorno global del usuario, equivalente a add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | Deshabilitar la habilidad especificada en el entorno de usuario global, equivalente a rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | Generar una lista de skills recomendados según los archivos de contexto del proyecto actual. |


### x claude skill info

Mostrar la información de índice del Skill especificado


- **Uso**:

```sh
x claude skill info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar el ID del Skill |


### x claude skill ll

Listar las plantillas de skill disponibles


- **Uso**:

```sh
x claude skill ll
```

### x claude skill ls

Listar todas las habilidades disponibles en el ámbito de usuario y de proyecto


- **Uso**:

```sh
x claude skill ls
```

### x claude skill add

Añade una skill al usuario o al proyecto


- **Uso**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de Skill a añadir |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--global`, `-g` | Añadir la habilidad al entorno de usuario global |


### x claude skill rm

Eliminar un skill del usuario o del proyecto


- **Uso**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de habilidad a eliminar |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--global`, `-g` | Eliminar el skill del entorno global del usuario |


### x claude skill use

Habilita la skill especificada en el entorno global del usuario, equivalente a add --global


- **Uso**:

```sh
x claude skill use <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de Skill a añadir |


### x claude skill unuse

Deshabilitar la habilidad especificada en el entorno de usuario global, equivalente a rm --global


- **Uso**:

```sh
x claude skill unuse <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de habilidad a eliminar |


### x claude skill suggest

Generar una lista de skills recomendados según los archivos de contexto del proyecto actual.


- **Uso**:

```sh
x claude skill suggest
```