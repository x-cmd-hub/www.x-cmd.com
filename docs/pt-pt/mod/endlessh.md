---
url: /pt-pt/mod/endlessh.md
---
# x endlessh

O módulo endlessh é um módulo wrapper baseado em Docker que oferece capacidades de inicialização rápida e gerenciamento para o endlessh-go.

O endlessh-go (https://github.com/shizunge/endlessh-go) é uma ferramenta honeypot implementada em Go. Herda os recursos poderosos do endlessh, como atrasar as respostas para colocar varredores maliciosos ou scripts de ataque automatizados em estado suspenso, consumindo assim o tempo e os recursos do atacante.

Ao contrário do endlessh, ele pode exportar métricas do Prometheus e painéis do Grafana, oferecendo aos usuários uma visualização mais intuitiva das fontes de ataque (usuários que precisarem do painel visual podem encontrar instruções detalhadas no repositório Github do endlessh-go).

## Exemplos

Criar e executar um contêiner endlessh usando a configuração padrão

```sh
x endlessh run
```

Criar e iniciar um contêiner endlessh chamado 'test'

```sh
x endlessh run --name test
```

Conectar-se via ssh ao contêiner endlessh em execução na porta 2222

```sh
x endlessh test
```

Mostrar os logs em execução do contêiner endlessh

```sh
x endlessh log
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x endlessh run](/pt-pt/mod/endlessh/run.md) | Criar e executar o contêiner endlessh |
| [x endlessh test](/pt-pt/mod/endlessh/test.md) | Conectar-se via ssh ao contêiner endlessh em execução |
| [x endlessh log](/pt-pt/mod/endlessh/log.md) | Mostrar os logs em execução do contêiner endlessh |
| [x endlessh status](/pt-pt/mod/endlessh/status.md) | Mostrar o status do contêiner endlessh |
| [x endlessh stop](/pt-pt/mod/endlessh/stop.md) | Parar o contêiner endlessh |
| [x endlessh restart](/pt-pt/mod/endlessh/restart.md) | Reiniciar o contêiner endlessh |
