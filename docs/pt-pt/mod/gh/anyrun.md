---
url: /pt-pt/mod/gh/anyrun.md
---
# x gh anyrun

Executor de scripts serverless via GitHub Actions


::: info Primeiro passo (uma vez por repositório): `x gh anyrun init -r <owner/repo>`
Envia o workflow para o repositório; tens de o fazer antes do primeiro `run`.
:::

::: info Os scripts locais são executados de acordo com a extensão: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
Usa `--` antes de comandos embebidos. `run` aguarda e imprime `output.log`; usa `wait` apenas com um Run ID.

Executa `init` novamente após atualizares o modelo de workflow.
:::

::: tip Útil para tarefas pontuais, verificações de rede de saída ou scripts que preferes não executar localmente.
O runner é ubuntu-latest com bash, python3 e bun; instala tudo o resto dentro do teu script.
:::


## Exemplos

Exemplo: configuração única do workflow para um repositório

```sh
x gh anyrun init -r <owner/repo>
```

Exemplo: executar um comando shell embebido e imprimir a saída

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Exemplo: executar um pipeline num runner Ubuntu limpo

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Exemplo: enviar e executar um shell script local

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Exemplo: executar um script Python local com python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Exemplo: executar um ficheiro TypeScript local com bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Cenário: executar usando o workflow do branch dev

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

Cenário: aguardar uma execução em segundo plano e imprimir a saída

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | Inicializa o fluxo de trabalho do anyrun no repositório |
| [x gh anyrun run](#x-gh-anyrun-run) | Executar um script no GitHub Actions |
| [x gh anyrun wait](#x-gh-anyrun-wait) | Aguardar a conclusão de uma execução de workflow |


### x gh anyrun init

Inicializa o fluxo de trabalho do anyrun no repositório



::: info Envia `.github/workflows/x-cmd-gh-anyrun.yml` para o repositório de destino.
Cada repositório precisa disto apenas uma vez; executa `init` novamente após atualizar o modelo de workflow no x-cmd.
:::


- **Exemplos**:

Exemplo: configuração única de um repositório

```sh
x gh anyrun init -r <owner/repo>
```

Exemplo: enviar o fluxo de trabalho para um branch específico

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

Cenário: reenviar após atualizar o modelo de workflow do anyrun

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **Utilização**:

```sh
x gh anyrun init
```

### x gh anyrun run

Executar um script no GitHub Actions



::: info Primeiro passo (uma vez por repositório): `x gh anyrun init -r <owner/repo>`
Necessário antes da primeira `run` nesse repositório.
:::

::: info Os scripts locais são executados consoante a extensão: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
Usa `--` antes de comandos embebidos. `run` aguarda e imprime `output.log`.
:::

::: tip Os comandos embebidos são guardados como `inline-command.sh` no runner e executados com bash.
Se a espera automática falhar, anota o Run ID impresso e usa `x gh anyrun wait -r <owner/repo> <run_id>`.
:::

::: tip
O runner é ubuntu-latest com bash, python3 e bun; instala tudo o resto dentro do teu script.
:::


- **Exemplos**:

Exemplo: executar um comando shell embebido

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Exemplo: comando embebido com espaços entre aspas (preservados de ponta a ponta)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

Exemplo: executar um pipeline num runner Ubuntu limpo

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Exemplo: enviar e executar um script shell local

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Exemplo: executar um script Python local com python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Exemplo: executar um ficheiro TypeScript local com bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Exemplo: executar um ficheiro JavaScript ESM local com bun

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

Cenário: usar o fluxo de trabalho do branch dev (após init nesse branch)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Utilização**:

```sh
x gh anyrun run <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Comando embebido ou caminho de um script local. Usa `--` para separar as opções do comando |


### x gh anyrun wait

Aguardar a conclusão de uma execução de workflow



::: info Consulta o estado da execução a cada 10 segundos até concluir, depois descarrega `x-cmd-gh-anyrun-output`
e imprime `output.log`. `run` já aguarda automaticamente; usa `wait` para uma execução desacoplada.
:::


- **Exemplos**:

Exemplo: aguardar uma execução e imprimir a saída

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

Cenário: listar as execuções de anyrun para encontrar um Run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Utilização**:

```sh
x gh anyrun wait <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (impresso por `x gh anyrun run`, ou obtido com `x gh action run ll`) |
