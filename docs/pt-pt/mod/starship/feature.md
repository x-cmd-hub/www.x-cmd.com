---
url: /pt-pt/mod/starship/feature.md
---
# x starship feature

Gerir os recursos do tema atual

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal predefinido será alterado. |
| [x starship feature cat](#x-starship-feature-cat) | Ver o ficheiro de configuração global de funcionalidades |
| [x starship feature get](#x-starship-feature-get) | Obter o valor do recurso especificado no ambiente atual |


### x starship feature use

Definir o recurso global do tema. Se o ambiente de terminal não for especificado, o valor do ambiente de terminal predefinido será alterado.


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config) |


### x starship feature use zshplugin

Carregar os plugins zsh predefinidos (zsh-syntax-highlighting, zsh-autosuggestions, zsh-config)


- **Utilização**:

```sh
x starship feature use zshplugin <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Estratégia<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

Ver o ficheiro de configuração global de funcionalidades


- **Utilização**:

```sh
x starship feature cat
```

### x starship feature get

Obter o valor do recurso especificado no ambiente atual


- **Utilização**:

```sh
x starship feature get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | funcionalidade<br>`zshplugin` |
