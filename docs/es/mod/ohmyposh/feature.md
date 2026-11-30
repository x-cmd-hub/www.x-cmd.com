---
url: /es/mod/ohmyposh/feature.md
---
# x ohmyposh feature

Gestionar las características del tema actual

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | Establecer la característica global del tema. Si no se especifica el entorno de terminal, se cambiará el valor del entorno de terminal predeterminado. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | Ver el archivo de configuración global de características |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | Obtener el valor de la característica especificada en el entorno actual |


### x ohmyposh feature use

Establecer la característica global del tema. Si no se especifica el entorno de terminal, se cambiará el valor del entorno de terminal predeterminado.


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | Cargar los complementos predeterminados de zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

Cargar los complementos predeterminados de zsh (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Estrategia<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

Ver el archivo de configuración global de características


- **Uso**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

Obtener el valor de la característica especificada en el entorno actual


- **Uso**:

```sh
x ohmyposh feature get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
