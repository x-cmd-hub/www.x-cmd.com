---
url: /pt-pt/mod/docker/run.md
---
# x docker run

Criar e executar um novo contentor a partir de uma imagem

## Utilização

```sh
x docker run [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--dind` | O contentor foi montado com `/var/run/docker.sock`, o que lhe dá controlo sobre o daemon do Docker. |
| `--pwd` | O diretório atual foi montado no diretório `/p` do contentor. |
| `--home` | O diretório home foi montado no diretório `/h` do contentor. |
| `-x` | Instalar x-cmd num novo contentor |
