---
url: /pt-br/mod/ohmyposh/feature.md
---
# x ohmyposh feature

Gerenciar os recursos do tema atual

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal padrão será alterado. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | Exibir o arquivo de configuração global de recursos |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | Obter o valor do recurso especificado no ambiente atual |


### x ohmyposh feature use

Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal padrão será alterado.


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

Exibir o arquivo de configuração global de recursos


- **Uso**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

Obter o valor do recurso especificado no ambiente atual


- **Uso**:

```sh
x ohmyposh feature get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | feature<br>`zshplugin` |
