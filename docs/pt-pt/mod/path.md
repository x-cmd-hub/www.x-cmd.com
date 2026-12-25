---
url: /pt-pt/mod/path.md
---
# x path

Ferramenta de linha de comandos para gerir a variável PATH

## Exemplos

Exemplo: usar a aplicação interativa para ver os diretórios do PATH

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x path ls](/pt-pt/mod/path/ls.md) | Listar os diretórios de ficheiros introduzidos pela variável PATH |
| [x path unshift](/pt-pt/mod/path/unshift.md) | Adicionar um novo diretório ao início da variável PATH |
| [x path push](/pt-pt/mod/path/push.md) | Adicionar um novo diretório de ficheiros ao final da variável PATH |
| [x path uniq](/pt-pt/mod/path/uniq.md) | Remover diretórios duplicados na variável PATH |
| [x path pop](/pt-pt/mod/path/pop.md) | Remover o último diretório da variável PATH |
| [x path rm](/pt-pt/mod/path/rm.md) | Remover o diretório de ficheiros introduzido pela variável PATH |
