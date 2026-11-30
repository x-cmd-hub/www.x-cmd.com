---
url: /es/mod/termux/prop.md
---
# x termux prop

Muestra información detallada de las propiedades del sistema Termux (casi mil elementos), embellecida a partir de la salida del comando getprop.

## Ejemplos

Ver la información de propiedades de Termux, equivalente a -&gt; x termux pp ls

```sh
x termux pp
```

Muestra toda la información de propiedades de Termux y filtra una propiedad concreta usando grep.

```sh
x termux pp | grep <property>
```

Muestra toda la información de propiedades de Termux y filtra las propiedades que empiezan por "sms" mediante una expresión regular, equivalente a -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

Muestra toda la información de propiedades de Termux en formato JSON y filtra las propiedades que empiezan por "sms" mediante una expresión regular, equivalente a -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

Muestra información de una propiedad específica de Termux - gsm.sim.operator.alpha, equivalente a -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | Muestra toda la información de propiedades de Termux -&gt; Este es el subcomando predeterminado de x termux pp. |
| [x termux prop get](#x-termux-prop-get) | Muestra información de una propiedad específica de Termux, equivalente al comando getprop. Los usuarios pueden llamar directamente al comando getprop. |


### x termux prop ls

Muestra toda la información de propiedades de Termux -&gt; Este es el subcomando predeterminado de x termux pp.


- **Ejemplos**:

Muestra toda la información de propiedades de Termux en formato JSON.

```sh
x termux pp ls -j
```

- **Uso**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Expresión regular utilizada para filtrar la información de propiedades de Termux. |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-j`, `--json` | Muestra toda la información de propiedades de Termux en formato JSON. |
| `-y`, `--yml` | Muestra toda la información de propiedades de Termux en formato YAML. |


### x termux prop get

Muestra información de una propiedad específica de Termux, equivalente al comando getprop. Los usuarios pueden llamar directamente al comando getprop.


- **Uso**:

```sh
x termux prop|pp get
```