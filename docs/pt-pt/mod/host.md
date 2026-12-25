---
url: /pt-pt/mod/host.md
---
# x host

Gere os mapeamentos locais de nome de host para endereço IP através do ficheiro /etc/hosts.

Oferece edição segura com cópia de segurança automática e tratamento de privilégios sudo.


::: tip Usa 'x host' ou 'x host app' para a vista interativa com paginação
Usa 'x host cat' para a saída completa em scripts de pipe

A edição exige privilégios sudo para /etc/hosts
:::


## Exemplos

Exemplo: mostrar os hosts com paginação sensível ao TTY

```sh
x host
```

Exemplo: ver todos os mapeamentos de nomes de host (adequado a pipes)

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x host cat](/pt-pt/mod/host/cat.md) | Mostrar o conteúdo do ficheiro hosts |
| [x host get](/pt-pt/mod/host/get.md) | Obter o endereço IP de um nome de host |
| [x host ed](/pt-pt/mod/host/ed.md) | Editar as entradas do ficheiro hosts |
| [x host fz](/pt-pt/mod/host/fz.md) | Localizador difuso interativo para hosts |
| [x host app](/pt-pt/mod/host/app.md) | Mostrar os hosts com paginação sensível ao TTY |
