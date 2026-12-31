---
url: /pt-br/mod/gh/anyrun.md
---
# x gh anyrun

Executor de scripts sem servidor via GitHub Actions


::: info Primeiro passo (uma vez por repositório): `x gh anyrun init -r <owner/repo>`
Envia o workflow para o repositório; você deve fazer isso antes do primeiro `run`.
:::

::: info Scripts locais são executados de acordo com a extensão: `.sh` → bash, `.py` → python3, `.js`/`.ts` → bun.
Use `--` antes de comandos embutidos. `run` aguarda e imprime `output.log`; use `wait` apenas com um Run ID.

Execute `init` novamente após atualizar o modelo de workflow.
:::

::: tip Útil para tarefas pontuais, verificações de rede de saída ou scripts que você prefere não executar localmente.
O runner é ubuntu-latest com bash, python3 e bun; instale qualquer outra coisa dentro do seu script.
:::


## Exemplo

Exemplo: configuração única do workflow para um repositório

```sh
x gh anyrun init -r <owner/repo>
```

Exemplo: executar um comando shell embutido e imprimir a saída

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Exemplo: executar um pipeline em um runner Ubuntu limpo

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

Exemplo: enviar e executar um script de shell local

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

Exemplo: executar um script Python local com python3

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

Exemplo: executar um arquivo TypeScript local com bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Cenário: executar usando o workflow do branch dev

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

Cenário: aguardar uma execução destacada e imprimir a saída

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | Inicializa o fluxo de trabalho do anyrun no repositório |
| [x gh anyrun run](#x-gh-anyrun-run) | Executar um script no GitHub Actions |
| [x gh anyrun wait](#x-gh-anyrun-wait) | Aguardar a conclusão de uma execução de workflow |


### x gh anyrun init

Inicializa o fluxo de trabalho do anyrun no repositório



::: info Envia `.github/workflows/x-cmd-gh-anyrun.yml` para o repositório de destino.
Cada repositório precisa disso apenas uma vez; execute `init` novamente após atualizar o modelo de workflow no x-cmd.
:::


- **Exemplo**:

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

- **Uso**:

```sh
x gh anyrun init
```

### x gh anyrun run

Executar um script no GitHub Actions



::: info Primeiro passo (uma vez por repositório): `x gh anyrun init -r <owner/repo>`
Necessário antes da primeira `run` nesse repositório.
:::

::: info Scripts locais são executados pela extensão: `.sh` → bash, `.py` → python3, `.js`/`.mjs`/`.cjs`/`.ts` → bun.
Use `--` antes de comandos embutidos. `run` aguarda e imprime `output.log`.
:::

::: tip Comandos embutidos são salvos como `inline-command.sh` no runner e executados com bash.
Se a espera automática falhar, anote o Run ID impresso e use `x gh anyrun wait -r <owner/repo> <run_id>`.
:::

::: tip
O runner é ubuntu-latest com bash, python3 e bun; instale qualquer outra coisa dentro do seu script.
:::


- **Exemplo**:

Exemplo: executar um comando shell embutido

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

Exemplo: comando embutido com espaços entre aspas (preservados de ponta a ponta)

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

Exemplo: executar um pipeline em um runner Ubuntu limpo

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

Exemplo: executar um arquivo TypeScript local com bun

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

Exemplo: executar um arquivo JavaScript ESM local com bun

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

Cenário: usar o fluxo de trabalho do branch dev (após init nesse branch)

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **Uso**:

```sh
x gh anyrun run <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Comando embutido ou caminho de um script local. Use `--` para separar as opções do comando |


### x gh anyrun wait

Aguardar a conclusão de uma execução de workflow



::: info Consulta o status da execução a cada 10 segundos até concluir, depois baixa `x-cmd-gh-anyrun-output`
e imprime `output.log`. `run` já espera automaticamente; use `wait` para uma execução desacoplada.
:::


- **Exemplo**:

Exemplo: aguardar uma execução e imprimir a saída

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

Cenário: listar as execuções de anyrun para encontrar um Run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **Uso**:

```sh
x gh anyrun wait <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (impresso por `x gh anyrun run`, ou obtido com `x gh action run ll`) |
