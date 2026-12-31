---
url: /pt-br/mod/pkg/ls.md
---
# x pkg ls

Liste todo o software baixado

## Exemplo

Liste os pacotes instalados e seus números de versão

```sh
x pkg ls
```

Liste todas as versões de java disponíveis para download

```sh
x pkg ls -a java
```

Liste as versões baixadas do node

```sh
x pkg ls -i node
```

## Uso

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-a`, `--all` |  | Liste o software ou as versões disponíveis para download |
| `-d`, `--downloaded` |  | Liste todos os candidatos e versões baixados |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-i`, `--installed` | Liste todos os candidatos e versões baixados |
