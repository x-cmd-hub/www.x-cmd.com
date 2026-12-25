---
url: /pt-pt/mod/endlessh.md
---
# x endlessh

O módulo endlessh é um módulo wrapper baseado em Docker que oferece capacidades de arranque rápido e gestão para o endlessh-go.

O endlessh-go (https://github.com/shizunge/endlessh-go) é uma ferramenta honeypot implementada em Go. Herda as poderosas funcionalidades do endlessh, como atrasar as respostas para colocar scanners maliciosos ou scripts de ataque automatizados em estado suspenso, consumindo assim o tempo e os recursos do atacante.

Ao contrário do endlessh, pode exportar métricas do Prometheus e painéis do Grafana, oferecendo aos utilizadores uma visualização mais intuitiva das fontes de ataque (os utilizadores que precisem do painel visual podem encontrar instruções detalhadas no repositório Github do endlessh-go).

## Exemplos

Criar e executar um contentor endlessh usando a configuração predefinida

```sh
x endlessh run
```

Criar e iniciar um contentor endlessh chamado 'test'

```sh
x endlessh run --name test
```

Ligar-se via ssh ao contentor endlessh em execução na porta 2222

```sh
x endlessh test
```

Mostrar os logs em execução do contentor endlessh

```sh
x endlessh log
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x endlessh run](/pt-pt/mod/endlessh/run.md) | Criar e executar o contentor endlessh |
| [x endlessh test](/pt-pt/mod/endlessh/test.md) | Ligar-se via ssh ao contentor endlessh em execução |
| [x endlessh log](/pt-pt/mod/endlessh/log.md) | Mostrar os logs em execução do contentor endlessh |
| [x endlessh status](/pt-pt/mod/endlessh/status.md) | Mostrar o estado do contentor endlessh |
| [x endlessh stop](/pt-pt/mod/endlessh/stop.md) | Parar o contentor endlessh |
| [x endlessh restart](/pt-pt/mod/endlessh/restart.md) | Reiniciar o contentor endlessh |
