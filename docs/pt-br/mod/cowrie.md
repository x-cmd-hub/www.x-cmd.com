---
url: /pt-br/mod/cowrie.md
---
# x cowrie

O módulo cowrie, construído sobre o Docker, oferece uma forma simples de iniciar e gerenciar o cowrie, facilitando que os usuários montem e testem seus próprios ambientes de honeypot.

O Cowrie (https://github.com/cowrie/cowrie) é um projeto de honeypot interativo de código aberto. Ele simula um ambiente real de serviços SSH e Telnet, permitindo que os atacantes se movam livremente dentro do honeypot, registrando todas as suas ações para posterior análise de seus padrões de ataque e coleta de código malicioso.

## Exemplo

Criar e executar um contêiner cowrie usando a configuração padrão

```sh
x cowrie run
```

Criar e iniciar um contêiner Cowrie chamado 'test'

```sh
x cowrie run --name test
```

Conectar-se ao contêiner cowrie em execução na porta 2223 usando ssh

```sh
x cowrie test
```

Mostrar os logs em execução do contêiner cowrie

```sh
x cowrie log
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cowrie run](/pt-br/mod/cowrie/run.md) | Criar e executar o contêiner cowrie |
| [x cowrie test](/pt-br/mod/cowrie/test.md) | Conectar-se ao contêiner Cowrie em execução usando ssh |
| [x cowrie log](/pt-br/mod/cowrie/log.md) | Mostrar os logs do contêiner cowrie |
| [x cowrie status](/pt-br/mod/cowrie/status.md) | Mostrar o status do contêiner cowrie |
| [x cowrie stop](/pt-br/mod/cowrie/stop.md) | Parar o contêiner cowrie |
| [x cowrie restart](/pt-br/mod/cowrie/restart.md) | Reiniciar o contêiner cowrie |
