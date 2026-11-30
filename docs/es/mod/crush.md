---
url: /es/mod/crush.md
---
# x crush

crush es un asistente basado en IA creado en Go por el equipo de Charm, diseñado para ayudar a los desarrolladores con el análisis de código, la integración de LSP y las interacciones conversacionales directamente desde la terminal.

Ofrece sugerencias de código contextuales, explicaciones y análisis, lo que lo convierte en una herramienta valiosa para agilizar los flujos de trabajo de desarrollo local.

Proyecto: https://github.com/charmbracelet/crush


::: tip
Las claves de API definidas por x gemini y x openai se pasan a crush mediante las variables de entorno OPENAI_API_KEY y GEMINI_API_KEY.
:::


## Ejemplos

Ejecutar en modo interactivo

```sh
x crush
```

Ejecutar con registro de depuración

```sh
x crush -d
```

Ejecutar con registro de depuración en un directorio concreto

```sh
x crush -d -c /path/to/project
```

Ejecutar una única instrucción no interactiva

```sh
x crush run "Explain the use of context in Go"
```

Ejecutar en modo peligroso (aceptar todos los permisos automáticamente)

```sh
x crush -y
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x crush init](#x-crush-init) | Inicializar la configuración del módulo crush mediante preguntas interactivas |
| [x crush cfg](#x-crush-cfg) | Gestionar los archivos de configuración y las preferencias del módulo crush |
| [x crush cur](#x-crush-cur) | Gestionar los valores predeterminados de la sesión actual de crush |


### x crush init

Inicializar la configuración del módulo crush mediante preguntas interactivas


- **Uso**:

```sh
x crush init|--init
```

### x crush cfg

Gestionar los archivos de configuración y las preferencias del módulo crush



::: info
- proxy: Configurar el proxy de red para las solicitudes de la API
:::


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | Borrar todos los valores predeterminados de la sesión y volver a los del archivo de configuración |
| [x crush cfg cat](#x-crush-cfg-cat) | Mostrar todos los valores predeterminados actuales de la sesión |
| [x crush cfg set](#x-crush-cfg-set) | Establecer los valores predeterminados de la sesión actual de crush que usa el módulo |


### x crush cfg clear

Borrar todos los valores predeterminados de la sesión y volver a los del archivo de configuración


- **Uso**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

Mostrar todos los valores predeterminados actuales de la sesión


- **Uso**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

Establecer los valores predeterminados de la sesión actual de crush que usa el módulo


- **Uso**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `proxy=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | Definir el proxy |


### x crush cfg set proxy=

Definir el proxy


- **Uso**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

Gestionar los valores predeterminados de la sesión actual de crush



::: info
- proxy: Configurar el proxy de red para las solicitudes de la API
:::


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | Establecer los valores predeterminados de la sesión actual de crush que usa el módulo |


### x crush cur set

Establecer los valores predeterminados de la sesión actual de crush que usa el módulo


- **Uso**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `proxy=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | Definir el proxy |


### x crush cur set proxy=

Definir el proxy


- **Uso**:

```sh
x crush cur|--cur set proxy=
```