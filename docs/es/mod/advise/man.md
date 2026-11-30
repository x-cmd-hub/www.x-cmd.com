---
url: /es/mod/advise/man.md
---
# x advise man

Gestionar los archivos advise jso de x-cmd/advise y bash/zsh-completion

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | Mostrar la lista de comandos de finalización admitidos por el x-cmd/advise y completion actuales |
| [x advise man update](#x-advise-man-update) | Buscar actualizaciones del paquete x-cmd/advise y completion |
| [x advise man rm](#x-advise-man-rm) | Eliminar los archivos de finalización especificados en x-cmd/advise o bash/zsh-completion |
| [x advise man which](#x-advise-man-which) | Devolver la ruta del archivo de finalización especificado en x-cmd/advise o bash/zsh-completion |
| [x advise man load](#x-advise-man-load) | Cargar la finalización de comandos con x-cmd/advise o bash/zsh-completion |


### x advise man ls

Mostrar la lista de comandos de finalización admitidos por el x-cmd/advise y completion actuales



::: warning
Si BASH_VERSION es menor que 4.2, no se puede usar bash-completion
:::


- **Uso**:

```sh
x advise man ls
```

### x advise man update

Buscar actualizaciones del paquete x-cmd/advise y completion


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | La actualización forzada descarga el paquete x-cmd/advise |
| [x advise man update completion](#x-advise-man-update-completion) | La actualización forzada descarga el paquete bash/zsh-completion |
| [x advise man update all](#x-advise-man-update-all) | La actualización forzada descarga los paquetes x-cmd/advise y bash/zsh-completion |


### x advise man update x-cmd

La actualización forzada descarga el paquete x-cmd/advise


- **Uso**:

```sh
x advise man update x-cmd
```

### x advise man update completion

La actualización forzada descarga el paquete bash/zsh-completion


- **Uso**:

```sh
x advise man update completion
```

### x advise man update all

La actualización forzada descarga los paquetes x-cmd/advise y bash/zsh-completion


- **Uso**:

```sh
x advise man update all
```

### x advise man rm

Eliminar los archivos de finalización especificados en x-cmd/advise o bash/zsh-completion


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | Eliminar el archivo de finalización especificado en x-cmd/advise |
| [x advise man rm completion](#x-advise-man-rm-completion) | Eliminar el archivo de finalización especificado en bash/zsh-completion |


### x advise man rm x-cmd

Eliminar el archivo de finalización especificado en x-cmd/advise


- **Uso**:

```sh
x advise man rm x-cmd <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Archivo de finalización de x-cmd/advise |


### x advise man rm completion

Eliminar el archivo de finalización especificado en bash/zsh-completion


- **Uso**:

```sh
x advise man rm completion <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Archivo de finalización de bash/zsh-completion |


### x advise man which

Devolver la ruta del archivo de finalización especificado en x-cmd/advise o bash/zsh-completion



::: warning
Si BASH_VERSION es menor que 4.2, no se puede usar bash-completion
:::


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | Devolver la ruta del archivo de finalización especificado en x-cmd/advise |
| [x advise man which completion](#x-advise-man-which-completion) | Devolver la ruta del archivo de finalización especificado en bash/zsh-completion |


### x advise man which x-cmd

Devolver la ruta del archivo de finalización especificado en x-cmd/advise



::: tip
Use `x advise man ls x-cmd` para ver qué comandos de advise tienen finalización
:::


- **Uso**:

```sh
x advise man which x-cmd <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Archivo de finalización de x-cmd/advise |


### x advise man which completion

Devolver la ruta del archivo de finalización especificado en bash/zsh-completion



::: tip
Use `x advise man ls completion` para ver qué comandos de bash/zsh-completion tienen finalización
:::


- **Uso**:

```sh
x advise man which completion <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Archivo de finalización de bash/zsh-completion |


### x advise man load

Cargar la finalización de comandos con x-cmd/advise o bash/zsh-completion



::: warning
Si BASH_VERSION es menor que 4.2, no se puede usar bash-completion
:::


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | Cargar la finalización de comandos con x-cmd/advise |
| [x advise man load completion](#x-advise-man-load-completion) | Cargar la finalización de comandos con bash/zsh-completion |
| [x advise man load all](#x-advise-man-load-all) | Cargar la finalización de comandos con x-cmd/advise y bash/zsh-completion |


### x advise man load x-cmd

Cargar la finalización de comandos con x-cmd/advise


- **Uso**:

```sh
x advise man load x-cmd <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Archivo de finalización de x-cmd/advise |


### x advise man load completion

Cargar la finalización de comandos con bash/zsh-completion


- **Uso**:

```sh
x advise man load completion
```

### x advise man load all

Cargar la finalización de comandos con x-cmd/advise y bash/zsh-completion


- **Uso**:

```sh
x advise man load all
```