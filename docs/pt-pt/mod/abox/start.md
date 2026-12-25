---
url: /pt-pt/mod/abox/start.md
---
# x abox start

Iniciar um novo contentor abox


::: tip Se não for especificado nenhum nome de contentor, é usado "abox-0" por defeito.
Ao usar --pass ou --key, --port é obrigatório.
:::


## Exemplos

Iniciar o contentor com chave pública SSH e mapeamento de porta

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

Remover o contentor predefinido

```sh
x abox rm
```

Iniciar o contentor predefinido (sem SSH)

```sh
x abox start
```

Iniciar o contentor com palavra-passe aleatória e ligar via SSH (vê a palavra-passe na saída de arranque)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

Iniciar o contentor chamado mybox com chave pública SSH e ligar com a chave privada correspondente

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

Iniciar o contentor a partilhar o Docker do anfitrião (os comandos docker funcionam diretamente dentro do contentor)

```sh
x abox start --dind
```

## Utilização

```sh
x abox start [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--key` |  | Caminho do ficheiro de chave pública SSH (requer --port) |
| `--pass` |  | Palavra-passe SSH (requer --port, usa "-" para gerar automaticamente uma palavra-passe aleatória) |
| `--port`, `-p` |  | Mapeamento de porta SSH (porta do anfitrião) |
| `--name`, `-n` |  | Nome do contentor |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--dind` | Montar o socket Docker do anfitrião para usar o Docker do anfitrião dentro do contentor (igual a x docker run --dind) |
