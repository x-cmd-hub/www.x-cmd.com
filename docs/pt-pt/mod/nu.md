---
url: /pt-pt/mod/nu.md
---
# x nu

nushell é um shell baseado em Rust que oferece uma interface de utilizador mais moderna e tem capacidades poderosas de processamento de dados.

Este módulo fornece principalmente suporte para invocar o conjunto de ferramentas x-cmd no nushell; e acrescenta funções como pesquisar no site oficial ( nushell.sh ) , usar sem instalação e gerar comandos nushell com um LLM.

## Exemplos

Modifica o ficheiro 'env.nu' para introduzir o conjunto de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula, etc.) no ambiente do nushell.

```sh
x nu --setup
```

Pesquisa no site nushell.sh conteúdo relacionado com "alias" e apresenta os resultados da pesquisa num formato de tabela interativa.

```sh
x nu : alias
```

Inicia o nushell. Se o nushell ainda não estiver instalado localmente, será instalado e usado automaticamente através do sistema x-cmd pkg (este processo não afetará as tuas variáveis de ambiente nem as tuas dependências).

```sh
x nu
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | Injetar x-cmd no ambiente do nushell |
| [x nu ddgo](#x-nu-ddgo) | Pesquisar informações relevantes no site do nushell com o DuckDuckGo |


### x nu setup

Injetar x-cmd no ambiente do nushell


- **Utilização**:

```sh
x nu setup|--setup
```

### x nu ddgo

Pesquisar informações relevantes no site do nushell com o DuckDuckGo


- **Utilização**:

```sh
x nu ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
