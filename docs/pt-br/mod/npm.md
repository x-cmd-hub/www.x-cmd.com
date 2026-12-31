---
url: /pt-br/mod/npm.md
---
# x npm

Gerenciador de pacotes do Node


::: info Estende o subcomando e as opções do 'npm'.
Consulte o site oficial https://docs.npmjs.com.

Consulte `x npm help` para mais informações.
:::


## Uso

```sh
x npm [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o comando `npm` e suas opções |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | Pesquisar informações relacionadas ao npm usando o DuckDuckGo |
| [x npm ddgoai](#x-npm-ddgoai) | Resumir uma lista de conteúdos sobre o npm usando o DuckDuckGo e o módulo de IA |
| [x npm install](#x-npm-install) | Instalar o pacote npm e suas dependências |


### x npm ddgo

Pesquisar informações relacionadas ao npm usando o DuckDuckGo


- **Exemplo**:

Pesquisar o pacote npm para gerar changelog

```sh
x npm : gen changelong package
```

- **Uso**:

```sh
x npm ddgo|: <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Palavra-chave de pesquisa |


### x npm ddgoai

Resumir uma lista de conteúdos sobre o npm usando o DuckDuckGo e o módulo de IA


- **Exemplo**:

Resumir uma lista de conteúdos sobre a ferramenta de git hooks do npm com os módulos ddgo e ai

```sh
x npm :: git hooks tool
```

- **Uso**:

```sh
x npm ddgoai|:: <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Palavra-chave alvo |


### x npm install

Instalar o pacote npm e suas dependências


- **Uso**:

```sh
x npm install|i [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--nv` | Ativar a seleção interativa de dependências do npm |
