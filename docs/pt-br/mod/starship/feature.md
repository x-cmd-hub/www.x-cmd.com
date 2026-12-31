---
url: /pt-br/mod/starship/feature.md
---
# x starship feature

Gerenciar os recursos do tema atual

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal padrão será alterado. |
| [x starship feature cat](#x-starship-feature-cat) | Ver o arquivo de configuração global de recursos |
| [x starship feature get](#x-starship-feature-get) | Obter o valor do recurso especificado no ambiente atual |


### x starship feature use

Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal padrão será alterado.


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

Carregar os plugins zsh padrão (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Uso**:

```sh
x starship feature use zshplugin <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

Ver o arquivo de configuração global de recursos


- **Uso**:

```sh
x starship feature cat
```

### x starship feature get

Obter o valor do recurso especificado no ambiente atual


- **Uso**:

```sh
x starship feature get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | recurso<br>`zshplugin` |
