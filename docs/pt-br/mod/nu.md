---
url: /pt-br/mod/nu.md
---
# x nu

nushell é um shell baseado em Rust que oferece uma interface de usuário mais moderna e suporta capacidades poderosas de processamento de dados.

Este módulo fornece principalmente suporte para invocar o conjunto de ferramentas x-cmd no nushell; e adiciona funções como pesquisar no site oficial ( nushell.sh ) , usar sem instalação e gerar comandos nushell com LLM.

## Exemplo

Modifique o arquivo 'env.nu' para introduzir o conjunto de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, comando vírgula, etc.) no ambiente do nushell.

```sh
x nu --setup
```

Pesquise no site nushell.sh por conteúdo relacionado a "alias" e exiba os resultados da pesquisa em um formato de tabela interativa.

```sh
x nu : alias
```

Inicie o nushell. Se o nushell ainda não estiver instalado localmente, ele será instalado e usado automaticamente através do sistema x-cmd pkg (este processo não afetará suas variáveis de ambiente nem suas dependências).

```sh
x nu
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | Injetar x-cmd no ambiente do nushell |
| [x nu ddgo](#x-nu-ddgo) | Pesquisar informações relevantes no site do nushell usando DuckDuckGo |


### x nu setup

Injetar x-cmd no ambiente do nushell


- **Uso**:

```sh
x nu setup|--setup
```

### x nu ddgo

Pesquisar informações relevantes no site do nushell usando DuckDuckGo


- **Uso**:

```sh
x nu ddgo|: <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
