---
url: /pt-br/mod/docker/run.md
---
# x docker run

Criar e executar um novo contêiner a partir de uma imagem

## Uso

```sh
x docker run [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--dind` | O contêiner foi montado com `/var/run/docker.sock`, o que lhe dá controle sobre o daemon do Docker. |
| `--pwd` | O diretório atual foi montado no diretório `/p` do contêiner. |
| `--home` | O diretório home foi montado no diretório `/h` do contêiner. |
| `-x` | Instalar x-cmd em um novo contêiner |
