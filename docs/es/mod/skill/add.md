---
url: /es/mod/skill/add.md
---
# x skill add

Añadir la skill al proyecto actual (se instala en .agents/skills/ y .claude/skills/ de forma predeterminada)


::: tip De forma predeterminada, se instala en .agents/skills/ y en .claude/skills/.
Usa --agent para limitar la instalación al directorio de un agente concreto.
:::

::: tip Al añadir skills con el prefijo clawhub/, el sistema selecciona automáticamente una fuente de datos según tu entorno de red.
Los usuarios de China usan el espejo de ByteDance/Volcano Engine (cn.clawhub-mirror.com) para mejorar la accesibilidad;

los usuarios internacionales usan la plataforma oficial de OpenCLAW (clawhub.ai).

Consulta: https://cn.clawhub-mirror.com/about o https://clawhub.ai/about
:::


## Ejemplos

Ejemplo: añadir la skill pptx (se instala en .agents/skills/ y .claude/skills/ de forma predeterminada)

```sh
x skill add anthropics/pptx
```

Ejemplo: añadir la skill pptx solo para el agente claude-code

```sh
x skill add anthropics/pptx --agent claude
```

Ejemplo: añadir la skill self-improving-agent desde Clawhub

```sh
x skill add clawhub/self-improving-agent
```

Ejemplo: añadir varias skills desde un repositorio de GitHub

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Ejemplo: añadir una skill desde GitHub, omitir la caché

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## Uso

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Origen de la skill (skills o URL de GitHub) |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--skill-dir` |  | Especificar el directorio de skills |
| `--agent`, `-a` |  | Especificar el tipo de agente de IA (limita la instalación solo al directorio de ese agente) |
| `--skill`, `-s` |  | Especificar el nombre de la skill a añadir |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--project`, `-p` | Instalar en el ámbito del proyecto |
| `--global`, `-g` | Instalar en el ámbito global |
| `--no-cache` | Omitir la caché, forzar la redescarga |
