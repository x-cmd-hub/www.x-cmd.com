---
url: /pt-br/mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) é uma alternativa interativa ao SSH que oferece roaming, conexões intermitentes, eco local inteligente e edição de linha.

Este módulo prioriza o uso do comando mosh local. Se ele não estiver disponível, será baixado e executado via pixi, sem necessidade de instalação e sem afetar seu ambiente nem as dependências do sistema (o Windows ainda não é suportado).

Para mais informações sobre o pixi, acesse https://prefix.dev/ ou execute `pixi --help`.

## Exemplo

Conectar-se a um servidor remoto

```sh
x mosh root@192.168.1.134
```

Selecionar a porta UDP 80 do Mosh

```sh
x mosh -p 80 root@192.168.1.134
```

Conectar-se a um servidor remoto usando a porta 2222

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

Equivalente ao comando 'mosh -h'

```sh
x mosh -- -h
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mosh --](/pt-br/mod/mosh/--.md) | Executar diretamente o comando 'mosh' |
