---
url: /pt-br/mod/host.md
---
# x host

Gerencie os mapeamentos locais de nome de host para endereço IP por meio do arquivo /etc/hosts.

Oferece edição segura com backup automático e tratamento de privilégios sudo.


::: tip Use 'x host' ou 'x host app' para exibição interativa com paginação
Use 'x host cat' para saída completa em scripts de pipe

A edição exige privilégios sudo para /etc/hosts
:::


## Exemplo

Exemplo: exibir os hosts com paginação consciente de TTY

```sh
x host
```

Exemplo: ver todos os mapeamentos de nomes de host (amigável a pipe)

```sh
x host cat
```

Exemplo: obter o endereço IP de localhost

```sh
x host get localhost
```

Exemplo: adicionar um mapeamento de domínio de desenvolvimento local

```sh
x host ed myapp.local=192.168.1.100
```

Exemplo: remover o mapeamento de nome de host

```sh
x host ed -myapp.local
```

Exemplo: Localizador difuso interativo para hosts

```sh
x host fz
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x host cat](/pt-br/mod/host/cat.md) | Exibir o conteúdo do arquivo hosts |
| [x host get](/pt-br/mod/host/get.md) | Obter o endereço IP de um nome de host |
| [x host ed](/pt-br/mod/host/ed.md) | Editar as entradas do arquivo hosts |
| [x host fz](/pt-br/mod/host/fz.md) | Localizador difuso interativo para hosts |
| [x host app](/pt-br/mod/host/app.md) | Exibir hosts com paginação consciente de TTY |
