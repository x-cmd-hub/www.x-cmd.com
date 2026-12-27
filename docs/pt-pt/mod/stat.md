---
url: /pt-pt/mod/stat.md
---
# x stat

Exibe informações de status de arquivos ou sistemas de arquivos.

Exibe metadados detalhados como permissões, proprietário, tamanho,

carimbos de data/hora e outros atributos do arquivo.

## Exemplos

Exemplo: Exibir os detalhes de todos os arquivos no caminho atual usando a TUI

```sh
x stat
```

Exemplo: Exibir o status detalhado de file.txt

```sh
x stat file.txt
```

Exemplo: Exibir o status do sistema de arquivos do diretório raiz

```sh
x stat -f /
```

Exemplo: Exibir o status do arquivo em formato JSON

```sh
x stat -j file.txt
```

Exemplo: Iniciar a interface interativa para navegar pelo status dos arquivos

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
| `#1` | arquivo |
