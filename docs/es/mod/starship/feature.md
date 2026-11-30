---
url: /es/mod/starship/feature.md
---
# x starship feature

Gestionar las funciones del tema actual

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | Establecer la característica global del tema. Si no se indica el entorno de terminal, se cambiará el valor del entorno de terminal predeterminado. |
| [x starship feature cat](#x-starship-feature-cat) | Ver el archivo de configuración global de características |
| [x starship feature get](#x-starship-feature-get) | Obtener el valor de la característica especificada en el entorno actual |


### x starship feature use

Establecer la característica global del tema. Si no se indica el entorno de terminal, se cambiará el valor del entorno de terminal predeterminado.


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | Cargar los complementos zsh predeterminados (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

Cargar los complementos zsh predeterminados (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x starship feature use zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

Ver el archivo de configuración global de características


- **Uso**:

```sh
x starship feature cat
```

### x starship feature get

Obtener el valor de la característica especificada en el entorno actual


- **Uso**:

```sh
x starship feature get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | función<br>`zshplugin` |
