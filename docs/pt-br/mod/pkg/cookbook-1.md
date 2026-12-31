---
url: /pt-br/mod/pkg/cookbook-1.md
---

# x pkg - Download e gerenciamento de ferramentas de linha de comando

Preocupado em instalar ferramentas de linha de comando? Não quer usar gerenciadores de pacotes complicados? O `x pkg` foi feito para você! Mais de 500 ferramentas selecionadas, sem necessidade de privilégios de root, instalação em um clique e prontas para usar.

## Início rápido

Instale ferramentas com uma única linha:

```sh
x pkg install jq       # Instalar o jq
x pkg install fzf     # Instalar o fzf
x pkg install bat     # Instalar o bat
```

## Três modos de uso

O `x pkg` oferece opções de uso flexíveis:

::::ul
:::li Execução direta
Sem instalação, invocação direta, sem poluir o ambiente
```sh
x jq '.foo' data.json
```
:::

:::li Uso na sessão
Disponível na sessão de shell atual
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li Instalação global
Adicionada permanentemente ao PATH, disponível em todos os shells
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## Busca de ferramentas

Não tem certeza se a ferramenta que você precisa está disponível? Busque primeiro:

```sh
x pkg search json      # Buscar ferramentas relacionadas a JSON
x pkg search git       # Buscar ferramentas relacionadas a Git
x pkg ls               # Listar todas as ferramentas disponíveis
```

## Gerenciamento de ferramentas

Gerenciar as ferramentas instaladas é igualmente simples:

```sh
x pkg ls installed     # Ver as ferramentas instaladas
x pkg rm <tool>        # Desinstalar a ferramenta
x pkg upgrade          # Atualizar as ferramentas
```

## Categorias de ferramentas

O `x pkg` reúne diversas ferramentas comumente usadas:

*   **Ferramentas de desenvolvimento**: git, docker, kubectl
*   **Processamento de texto**: jq, yq, fzf, bat
*   **Ferramentas de sistema**: htop, btop, curl, wget
*   **Ferramentas de rede**: httpie, curlie

::: tip
Todas as ferramentas são testadas e otimizadas para garantir uma operação estável em diferentes plataformas. Não se preocupe com problemas de dependências!
:::
