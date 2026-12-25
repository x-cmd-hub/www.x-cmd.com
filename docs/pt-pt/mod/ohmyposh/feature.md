---
url: /pt-pt/mod/ohmyposh/feature.md
---
# x ohmyposh feature

Gerir os recursos do tema atual

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal predefinido será alterado. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | Apresentar o ficheiro de configuração global de recursos |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | Obter o valor do recurso especificado no ambiente atual |


### x ohmyposh feature use

Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal predefinido será alterado.


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config) |


### x ohmyposh feature use zshplugin

Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config)


- **Utilização**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

Apresentar o ficheiro de configuração global de recursos


- **Utilização**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

Obter o valor do recurso especificado no ambiente atual


- **Utilização**:

```sh
x ohmyposh feature get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
