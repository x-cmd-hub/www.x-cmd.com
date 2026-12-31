---
url: /pt-br/mod/abox/start.md
---
# x abox start

Iniciar um novo contêiner abox


::: tip Se nenhum nome de contêiner for especificado, "abox-0" é usado por padrão.
Ao usar --pass ou --key, --port é obrigatório.
:::


## Exemplo

Iniciar o contêiner com chave pública SSH e mapeamento de porta

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

Remover o contêiner padrão

```sh
x abox rm
```

Iniciar o contêiner padrão (sem SSH)

```sh
x abox start
```

Iniciar o contêiner com senha aleatória e conectar via SSH (veja a senha na saída de inicialização)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

Iniciar o contêiner chamado mybox com chave pública SSH e conectar usando a chave privada correspondente

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

Iniciar o contêiner compartilhando o Docker do host (os comandos docker funcionam diretamente dentro do contêiner)

```sh
x abox start --dind
```

## Uso

```sh
x abox start [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--key` |  | Caminho do arquivo de chave pública SSH (requer --port) |
| `--pass` |  | Senha SSH (requer --port, use "-" para gerar uma senha aleatória automaticamente) |
| `--port`, `-p` |  | Mapeamento de porta SSH (porta do host) |
| `--name`, `-n` |  | Nome do contêiner |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--dind` | Montar o socket Docker do host para usar o Docker do host dentro do contêiner (igual a x docker run --dind) |
