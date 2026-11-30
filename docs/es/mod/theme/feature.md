---
url: /es/mod/theme/feature.md
---
# x theme feature

Administrar las características del tema actual

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | Establecer la característica global del tema. Si no se especifica el entorno de terminal, se cambiará el valor del entorno de terminal predeterminado. |
| [x theme feature try](#x-theme-feature-try) | Establecer la característica de tema del entorno de terminal actual |
| [x theme feature reload](#x-theme-feature-reload) | Recargar la configuración de características del entorno actual |
| [x theme feature cat](#x-theme-feature-cat) | Ver el archivo de configuración global de características |
| [x theme feature get](#x-theme-feature-get) | Obtener el valor de la característica especificada en el entorno actual |


### x theme feature use

Establecer la característica global del tema. Si no se especifica el entorno de terminal, se cambiará el valor del entorno de terminal predeterminado.



::: tip Al personalizar un tema de símbolos, el formato del símbolo es (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP puede ser cualquier carácter individual
p. ej. symbol --custom /$/$/%/
:::


- **Ejemplos**:

Establecer la característica global del tema para habilitar las características transitorias de forma predeterminada

```sh
x theme feature use transient_enable always
```

Establecer la característica global del tema para deshabilitar las características transitorias de forma predeterminada

```sh
x theme feature use transient_enable never
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | Activar la función transitoria |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | Activar la función cwd transitoria, y habrá indicaciones en distintos directorios. |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | Activar la función cwd transitoria, y el tiempo se mostrará en ps1 transitorio |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | Seleccionar la función de símbolos |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | Seleccionar la función de emojis |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | Cargar los complementos zsh predeterminados (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | Registrar el tiempo de ejecución del comando, solo parte de los temas admite esta función |


### x theme feature use transient_enable

Activar la función transitoria


- **Uso**:

```sh
x theme feature use transient_enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

Activar la función cwd transitoria, y habrá indicaciones en distintos directorios.


- **Uso**:

```sh
x theme feature use transient_cwd <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

Activar la función cwd transitoria, y el tiempo se mostrará en ps1 transitorio


- **Uso**:

```sh
x theme feature use transient_time <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

Seleccionar la función de símbolos


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | Seleccionar un tema de símbolos existente |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | Tema de símbolos personalizado |


### x theme feature use symbol --topic

Seleccionar un tema de símbolos existente


- **Uso**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del tema<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

Tema de símbolos personalizado


- **Uso**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | cadena de símbolo |


### x theme feature use emoji

Seleccionar la función de emojis


- **Ejemplos**:

Usar el emoji de café para el tema actual

```sh
x theme feature try emoji ☕
```

Usar curl para obtener el emoji del clima para el tema actual

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Uso**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Emoji personalizado<br>`undefined` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | Seleccionar un tema de emojis existente |


### x theme feature use emoji --topic

Seleccionar un tema de emojis existente


- **Uso**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del tema |


### x theme feature use zshplugin

Cargar los complementos zsh predeterminados (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x theme feature use zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

Registrar el tiempo de ejecución del comando, solo parte de los temas admite esta función


- **Uso**:

```sh
x theme feature use exectime <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

Establecer la característica de tema del entorno de terminal actual



::: tip Al personalizar un tema de símbolos, el formato del símbolo es (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP puede ser cualquier carácter individual
p. ej. symbol --custom /$/$/%/
:::


- **Ejemplos**:

Establecer el tema del entorno de terminal actual. La característica transitoria está habilitada de forma predeterminada.

```sh
x theme feature try transient_enable always
```

Establecer el tema del entorno de terminal actual. La característica transitoria está deshabilitada de forma predeterminada.

```sh
x theme feature try transient_enable never
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | Activar la función transitoria |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | Activar la función cwd transitoria, y habrá indicaciones en distintos directorios. |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | Activar la función cwd transitoria, y el tiempo se mostrará en ps1 transitorio |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | Seleccionar la función de símbolos |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | Seleccionar la función de emojis |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | Cargar los complementos zsh predeterminados (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | Registrar el tiempo de ejecución del comando, solo parte de los temas admite esta función |


### x theme feature try transient_enable

Activar la función transitoria


- **Uso**:

```sh
x theme feature try transient_enable <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

Activar la función cwd transitoria, y habrá indicaciones en distintos directorios.


- **Uso**:

```sh
x theme feature try transient_cwd <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

Activar la función cwd transitoria, y el tiempo se mostrará en ps1 transitorio


- **Uso**:

```sh
x theme feature try transient_time <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

Seleccionar la función de símbolos


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | Seleccionar un tema de símbolos existente |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | Tema de símbolos personalizado |


### x theme feature try symbol --topic

Seleccionar un tema de símbolos existente


- **Uso**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del tema<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

Tema de símbolos personalizado


- **Uso**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | cadena de símbolo |


### x theme feature try emoji

Seleccionar la función de emojis


- **Ejemplos**:

Usar el emoji de café para el tema actual

```sh
x theme feature try emoji ☕
```

Usar curl para obtener el emoji del clima para el tema actual

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Uso**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Emoji personalizado<br>`undefined` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | Seleccionar un tema de emojis existente |


### x theme feature try emoji --topic

Seleccionar un tema de emojis existente


- **Uso**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del tema |


### x theme feature try zshplugin

Cargar los complementos zsh predeterminados (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x theme feature try zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

Registrar el tiempo de ejecución del comando, solo parte de los temas admite esta función


- **Uso**:

```sh
x theme feature try exectime <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

Recargar la configuración de características del entorno actual


- **Uso**:

```sh
x theme feature reload
```

### x theme feature cat

Ver el archivo de configuración global de características


- **Uso**:

```sh
x theme feature cat
```

### x theme feature get

Obtener el valor de la característica especificada en el entorno actual


- **Uso**:

```sh
x theme feature get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | característica<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
