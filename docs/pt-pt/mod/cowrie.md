---
url: /pt-pt/mod/cowrie.md
---
# x cowrie

O módulo cowrie, construído sobre o Docker, oferece uma forma simples de iniciar e gerir o cowrie, facilitando aos utilizadores a montagem e o teste dos seus próprios ambientes de honeypot.

O Cowrie (https://github.com/cowrie/cowrie) é um projeto de honeypot interativo de código aberto. Simula um ambiente real de serviços SSH e Telnet, permitindo que os atacantes se movam livremente dentro do honeypot, registando todas as suas ações para posterior análise dos seus padrões de ataque e recolha de código malicioso.

## Exemplos

Criar e executar um contentor cowrie usando a configuração predefinida

```sh
x cowrie run
```

Criar e iniciar um contentor Cowrie chamado 'test'

```sh
x cowrie run --name test
```

Ligar-se ao contentor cowrie em execução na porta 2223 usando ssh

```sh
x cowrie test
```

Mostrar os logs de execução do contentor cowrie

```sh
x cowrie log
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cowrie run](/pt-pt/mod/cowrie/run.md) | Criar e executar o contentor cowrie |
| [x cowrie test](/pt-pt/mod/cowrie/test.md) | Ligar-se ao contentor Cowrie em execução usando ssh |
| [x cowrie log](/pt-pt/mod/cowrie/log.md) | Mostrar os logs do contentor cowrie |
| [x cowrie status](/pt-pt/mod/cowrie/status.md) | Mostrar o estado do contentor cowrie |
| [x cowrie stop](/pt-pt/mod/cowrie/stop.md) | Parar o contentor cowrie |
| [x cowrie restart](/pt-pt/mod/cowrie/restart.md) | Reiniciar o contentor cowrie |
