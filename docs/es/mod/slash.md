---
url: /es/mod/slash.md
---
# x slash

Analiza automáticamente comandos y habilidades de varios directorios de herramientas de agent, y regístralos como /command ejecutable directamente en el shell.

Directorios analizados: .claude, .agents, .codex, .config/opencode, .openclaw

Admite los formatos commands/*.md y skills/*/SKILL.md.

Se ejecuta mediante x agent request, sin limitarse a una plataforma de agent concreta.

## Ejemplos

Cargar los slash commands compilados

```sh
x slash init
```

Listar todos los slash commands registrados

```sh
x slash ls
```

Mostrar la configuración de registro del comando review

```sh
x slash get review
```

Habilitar el comando review

```sh
x slash enable review
```

Deshabilitar el comando review

```sh
x slash disable review
```

Comprobar y restaurar automáticamente la configuración

```sh
x slash check
```

Ejecutar un slash command mediante x slash run

```sh
x slash run review "Check the changes in this PR"
```

Ejemplo: revisar los cambios de código actuales

```sh
/review "Check the changes in this PR"
```

Ejemplo: simplificar y refactorizar código complejo

```sh
/simplify "This logic is too complex"
```

Ejemplo: realizar una auditoría de seguridad

```sh
/security-review "Audit the authentication module"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x slash init](/es/mod/slash/init.md) | Cargar los slash commands compilados al iniciar el shell |
| [x slash ls](/es/mod/slash/ls.md) | Listar todos los slash commands registrados |
| [x slash compile](/es/mod/slash/compile.md) | Compilar el código de las funciones de shell |
| [x slash cat](/es/mod/slash/cat.md) | Ver el contenido del archivo de configuración actual |
| [x slash check](/es/mod/slash/check.md) | Comprobar y restaurar automáticamente la configuración |
| [x slash get](/es/mod/slash/get.md) | Obtener la configuración del slash command especificado |
| [x slash enable](/es/mod/slash/enable.md) | Habilitar el slash command especificado |
| [x slash disable](/es/mod/slash/disable.md) | Deshabilitar el slash command especificado |
| [x slash run](/es/mod/slash/run.md) | Ejecutar el slash command especificado mediante x agent request |
