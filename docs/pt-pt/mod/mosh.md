---
url: /pt-pt/mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) é uma alternativa interativa ao SSH que oferece roaming, suporte a ligações intermitentes, eco local inteligente e edição de linha.

Este módulo dá prioridade ao uso do comando mosh local. Se não estiver disponível, será descarregado e executado através do pixi, sem necessidade de instalação e sem afetar o teu ambiente nem as dependências do sistema (o Windows ainda não é suportado).

Para mais informações sobre o pixi, acede a https://prefix.dev/ ou executa `pixi --help`.

## Exemplos

Ligar-se a um servidor remoto

```sh
x mosh root@192.168.1.134
```

Selecionar a porta UDP 80 do Mosh

```sh
x mosh -p 80 root@192.168.1.134
```

Ligar-se a um servidor remoto através da porta 2222

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

Equivalente ao comando 'mosh -h'

```sh
x mosh -- -h
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mosh --](/pt-pt/mod/mosh/--.md) | Executar diretamente o comando 'mosh' |
