---
url: /pt-pt/mod/stat.md
---
# x stat

Apresenta informações de estado de ficheiros ou sistemas de ficheiros.

Apresenta metadados detalhados como permissões, proprietário, tamanho,

carimbos de data/hora e outros atributos do ficheiro.

## Exemplos

Exemplo: Apresentar os detalhes de todos os ficheiros no caminho atual usando a TUI

```sh
x stat
```

Exemplo: Apresentar o estado detalhado de file.txt

```sh
x stat file.txt
```

Exemplo: Apresentar o estado do sistema de ficheiros do diretório raiz

```sh
x stat -f /
```

Exemplo: Apresentar o estado do ficheiro em formato JSON

```sh
x stat -j file.txt
```

Exemplo: Iniciar a interface interativa para navegar pelo estado dos ficheiros

```sh
x stat --app
```

## Utilização

```sh
x stat <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ficheiro |
