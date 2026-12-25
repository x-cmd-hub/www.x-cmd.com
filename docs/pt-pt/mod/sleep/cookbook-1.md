---
url: /pt-pt/mod/sleep/cookbook-1.md
---

# Tarefas agendadas sem Crontab | x sleep

Precisas de executar uma tarefa de forma recorrente, mas tem pavor de configurar o Crontab? A sintaxe é confusa e fácil de errar.

O `x sleep` é uma ferramenta de tarefas recorrentes do x-cmd. **Sem Crontab** — um único comando resolve as tuas tarefas recorrentes.

## Início rápido

```bash
# Executar o comando a cada 5 segundos
x sleep schd -i 5s -- echo "tick"

# Executar o comando a cada 5 segundos, parar após 10 execuções
x sleep schd -i 5s -n 10 -- echo "tick"

# Executar o script de backup a cada hora
x sleep schd -i 1h -- backup.sh
```

- Pressiona `Ctrl + C` para parar a tarefa recorrente.
- Formato de tempo: `s` (segundos), `m` (minutos), `h` (horas), `d` (dias)

## Uso comum

### Caso de uso 1: lembrete recorrente (a cada 25 minutos)

```bash
x sleep schd -i 25m -- say "Faça uma pausa"
```

:::tip
utilizadores de macOS: o comando `say` pode dar-te lembretes por voz para fazer uma pausa!
:::

### Caso de uso 2: teste em loop (a cada 10 segundos)

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` significa parar automaticamente após 5 execuções.

### Caso de uso 3: monitorizar logs (a cada segundo)

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Comparação com o Crontab

| Requisito | Crontab | x sleep schd |
|-------------|---------|--------------|
| A cada 5 segundos | ❌ Não compatíveis | `x sleep schd -i 5s cmd` |
| A cada minuto | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| A cada hora | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| Diariamente à meia-noite | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## Perguntas frequentes

### Q: Qual a diferença em relação ao Crontab?

Principais diferenças:
- **Mais simples**: não precisa de lembrar de sintaxes de tempo complexas
- **Nível de segundos**: a unidade mínima do Crontab são minutos, o schd tem suporte a segundos
- **Temporário**: não precisa de editar ficheiro de configuração, ótimo para tarefas temporárias
- **Interrompível**: pressiona Ctrl+C a qualquer momento para parar, o Crontab exige remoção manual

### Q: A tarefa para se eu fechar a janela?

Sim, ela para. O `x sleep schd` executa como processo em primeiro plano e termina a quar a janela é fechada. Para executar em segundo plano, combina com o `nohup`:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```
