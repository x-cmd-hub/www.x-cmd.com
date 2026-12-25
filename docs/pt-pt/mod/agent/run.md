---
url: /pt-pt/mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[Alias de atalho] Equivalente a `x agent job run`, executa uma tarefa com configuração de agente predefinida


::: tip
Alias de atalho: `x agent run` é uma forma abreviada de `x agent job run`, totalmente equivalente
:::

::: tip Diferença entre run e exec:
- run: requer a configuração agent.md, ideal para fluxos de trabalho normalizados e reutilizáveis


- exec: descrição direta, ideal para tarefas únicas e exploratórias



run aceita todos os parâmetros de exec (--harness, --max-iterations, etc.)
:::

::: tip Exemplo de formato do ficheiro agent.md:
```

# Role

You are a senior frontend developer.


# Rules

- Use TypeScript

- Follow React best practices

```



Ficheiros suportados: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip Combinações comuns de parâmetros:
--yolo: confirmar automaticamente operações perigosas (por exemplo, eliminar ficheiros)



--skill: carregar skills adicionais, por exemplo `x agent run --skill python --skill docker ./agent.md "deploy"`



--goal: substituir o objetivo da tarefa do ficheiro de configuração



--prompt: adicionar um prompt de sistema
:::


## Exemplos

Exemplo: executar uma tarefa normalizada com a configuração agent.md

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

Exemplo: deploy automático em modo yolo (sem confirmação de operações perigosas)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

Exemplo: job-id especificado + skills, fácil acompanhamento posterior do estado

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

Exemplo: limitar iterações + modo de depuração, localizar problemas rapidamente

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

Exemplo: harness específico + sessão contínua para tarefas longas

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## Utilização

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro ou diretório de configuração do agent |
| `#n` | Argumentos adicionais/texto de descrição |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--skill` |  | Carregar skills adicionais (pode ser usado várias vezes) |
| `--job-dir` |  | Caminho pai do diretório de registos de tarefas |
| `--job-id` |  | ID da tarefa (timestamp gerado automaticamente por predefinição, por exemplo 260527_193035) |
| `--goal` |  | Substituir a descrição do objetivo da tarefa |
| `--prompt` |  | Adicionar um prompt de sistema |
| `--exp` |  | Injetar experiência e lições históricas (influencia as decisões da IA) |
| `--harness` |  | Especificar a interface da ferramenta de IA |
| `--max-iterations` |  | Número máximo de iterações (evita ciclos infinitos, predefinição 100) |
| `--inrow` |  | Limite de paragem por falta de progresso consecutiva (predefinição 2) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--continuous` | Modo de sessão contínua (todas as iterações partilham uma sessão, preservando o contexto completo) |
| `--debug` | Imprimir logs de depuração, ver os pedidos internos de cada iteração |
