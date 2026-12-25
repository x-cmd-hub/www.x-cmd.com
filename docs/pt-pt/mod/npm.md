---
url: /pt-pt/mod/npm.md
---
# x npm

Gestor de pacotes do Node


::: info Estende o subcomando e as opções do 'npm'.
Consulta o site oficial https://docs.npmjs.com.

Consulta `x npm help` para mais informações.
:::


## Utilização

```sh
x npm [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o comando `npm` e as suas opções |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | Pesquisar informações relacionadas com o npm com o DuckDuckGo |
| [x npm ddgoai](#x-npm-ddgoai) | Resumir uma lista de conteúdos sobre o npm com o DuckDuckGo e o módulo de IA |
| [x npm install](#x-npm-install) | Instalar o pacote npm e as suas dependências |


### x npm ddgo

Pesquisar informações relacionadas com o npm com o DuckDuckGo


- **Exemplos**:

Pesquisar o pacote npm para gerar changelog

```sh
x npm : gen changelong package
```

- **Utilização**:

```sh
x npm ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Palavra-chave de pesquisa |


### x npm ddgoai

Resumir uma lista de conteúdos sobre o npm com o DuckDuckGo e o módulo de IA


- **Exemplos**:

Resumir uma lista de conteúdos sobre a ferramenta de git hooks do npm com os módulos ddgo e ai

```sh
x npm :: git hooks tool
```

- **Utilização**:

```sh
x npm ddgoai|:: <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Palavra-chave alvo |


### x npm install

Instalar o pacote npm e as suas dependências


- **Utilização**:

```sh
x npm install|i [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--nv` | Ativar a seleção interativa de dependências do npm |
