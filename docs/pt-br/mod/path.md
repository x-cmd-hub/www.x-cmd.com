---
url: /pt-br/mod/path.md
---
# x path

Ferramenta de linha de comando para gerenciar a variável PATH

## Exemplo

Exemplo: usar o aplicativo interativo para ver os diretórios do PATH

```sh
x path
```

Exemplo: adicionar um diretório ao início do PATH

```sh
x path unshift /usr/bin
```

Exemplo: adicionar um diretório ao final do PATH

```sh
x path push /usr/local/bin
```

Exemplo: remover diretórios duplicados do PATH

```sh
x path uniq
```

Exemplo: remover o diretório /bin do PATH

```sh
x path rm /bin
```

Exemplo: remover o último diretório do PATH

```sh
x path pop
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x path ls](/pt-br/mod/path/ls.md) | Listar os diretórios de arquivos introduzidos pela variável PATH |
| [x path unshift](/pt-br/mod/path/unshift.md) | Adicionar um novo diretório ao início da variável PATH |
| [x path push](/pt-br/mod/path/push.md) | Adicionar um novo diretório de arquivos ao final da variável PATH |
| [x path uniq](/pt-br/mod/path/uniq.md) | Remover diretórios duplicados na variável PATH |
| [x path pop](/pt-br/mod/path/pop.md) | Remover o último diretório da variável PATH |
| [x path rm](/pt-br/mod/path/rm.md) | Remover o diretório de arquivos introduzido pela variável PATH |
