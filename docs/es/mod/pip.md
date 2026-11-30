---
url: /es/mod/pip.md
---
# x pip

Comando pip mejorado


::: info Extiende las opciones de 'pip'.
Consulte el sitio web oficial https://pip.pypa.io/en/stable/.

Consulte `x pip help` para más información.
:::


## Uso

```sh
x pip [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende los subcomandos u opciones de `pip` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | Usar la interfaz interactiva para seleccionar qué aplicaciones instalar |
| [x pip install](#x-pip-install) | Instalar paquetes |
| [x pip audit](#x-pip-audit) | Analizar el entorno de Python en busca de paquetes con vulnerabilidades conocidas |


### x pip --nv

Usar la interfaz interactiva para seleccionar qué aplicaciones instalar


- **Uso**:

```sh
x pip --nv
```

### x pip install

Instalar paquetes


- **Uso**:

```sh
x pip install <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la aplicación |


### x pip audit

Analizar el entorno de Python en busca de paquetes con vulnerabilidades conocidas


- **Uso**:

```sh
x pip audit
```