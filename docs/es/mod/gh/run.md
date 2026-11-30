---
url: /es/mod/gh/run.md
---
# x gh run

abreviatura de `x gh action run`

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh run ls](#x-gh-run-ls) | La interfaz interactiva muestra información de ejecuciones de flujo de trabajo |
| [x gh run ll](#x-gh-run-ll) | Lista la información de las ejecuciones de flujo de trabajo de un repositorio. |
| [x gh run info](#x-gh-run-info) | Obtener información de la ejecución del flujo de trabajo |
| [x gh run view](#x-gh-run-view) | Lista el resumen de trabajos de una ejecución de flujo de trabajo |
| [x gh run cancel](#x-gh-run-cancel) | Cancela la información de una ejecución de flujo de trabajo |
| [x gh run rerun](#x-gh-run-rerun) | Vuelve a ejecutar una ejecución de flujo de trabajo |
| [x gh run browse](#x-gh-run-browse) | Abre las ejecuciones de flujo de trabajo en el navegador |
| [x gh run log](#x-gh-run-log) | Ver el registro de las ejecuciones de flujo de trabajo |


### x gh run ls

La interfaz interactiva muestra información de ejecuciones de flujo de trabajo


- **Ejemplos**:

Tabla interactiva que muestra los flujos de trabajo del repositorio x-cmd/xx

```sh
x gh action run ls -r x-cmd/xx
```

- **Uso**:

```sh
x gh run ls
```

### x gh run ll

Lista la información de las ejecuciones de flujo de trabajo de un repositorio.


- **Ejemplos**:

Tabla de terminal que muestra los flujos de trabajo del repositorio x-cmd/xx

```sh
x gh action run ll -r x-cmd/xx
```

- **Uso**:

```sh
x gh run ll
```

### x gh run info

Obtener información de la ejecución del flujo de trabajo


- **Ejemplos**:

Muestra la información de la ejecución con ID 9458657731 en el repositorio x-cmd/xx

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh run info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (obténgalo con `x gh action run ls`) |


### x gh run view

Lista el resumen de trabajos de una ejecución de flujo de trabajo


- **Ejemplos**:

Muestra la información de los trabajos de la ejecución con ID 9458657731 en el repositorio x-cmd/xx

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh run view|v <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (obténgalo con `x gh action run ls`) |


### x gh run cancel

Cancela la información de una ejecución de flujo de trabajo


- **Ejemplos**:

Cancela la información de los trabajos de la ejecución con ID 9458657731 en el repositorio x-cmd/xx

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh run cancel <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (obténgalo con `x gh action run ls`) |


### x gh run rerun

Vuelve a ejecutar una ejecución de flujo de trabajo


- **Ejemplos**:

Vuelve a ejecutar la información de los trabajos de la ejecución con ID 9458657731 en el repositorio x-cmd/xx

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh run rerun <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (obténgalo con `x gh action run ls`) |


### x gh run browse

Abre las ejecuciones de flujo de trabajo en el navegador


- **Ejemplos**:

Abre en el navegador web la información de los trabajos de la ejecución con ID `9458657731` en el repositorio `x-cmd/xx`.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh run browse|b <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (obténgalo con `x gh action run ls`) |


### x gh run log

Ver el registro de las ejecuciones de flujo de trabajo


- **Ejemplos**:

Ver los registros de la ejecución con ID 9458657731 en el repositorio x-cmd/xx.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh run log <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de ejecución (obténgalo con `x gh action run ls`) |
