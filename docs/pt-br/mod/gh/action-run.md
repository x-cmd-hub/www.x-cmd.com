---
url: /pt-br/mod/gh/action-run.md
---
# x gh action run

Gerenciamento de execuções

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh action run ls](#x-gh-action-run-ls) | A interface interativa exibe informações de execuções de fluxo de trabalho |
| [x gh action run ll](#x-gh-action-run-ll) | Lista as informações de execuções de fluxo de trabalho em um repositório. |
| [x gh action run info](#x-gh-action-run-info) | Obter informações de execução do fluxo de trabalho |
| [x gh action run view](#x-gh-action-run-view) | Lista o resumo dos jobs de uma execução de fluxo de trabalho |
| [x gh action run cancel](#x-gh-action-run-cancel) | Cancela as informações de uma execução de fluxo de trabalho |
| [x gh action run rerun](#x-gh-action-run-rerun) | Reexecuta uma execução de fluxo de trabalho |
| [x gh action run browse](#x-gh-action-run-browse) | Abre as execuções de fluxo de trabalho no navegador |
| [x gh action run log](#x-gh-action-run-log) | Exibir o log de execuções de fluxo de trabalho |


### x gh action run ls

A interface interativa exibe informações de execuções de fluxo de trabalho


- **Exemplo**:

Tabela interativa exibindo os fluxos de trabalho do repositório x-cmd/xx

```sh
x gh action run ls -r x-cmd/xx
```

- **Uso**:

```sh
x gh action run ls
```

### x gh action run ll

Lista as informações de execuções de fluxo de trabalho em um repositório.


- **Exemplo**:

Tabela de terminal exibindo os fluxos de trabalho do repositório x-cmd/xx

```sh
x gh action run ll -r x-cmd/xx
```

- **Uso**:

```sh
x gh action run ll
```

### x gh action run info

Obter informações de execução do fluxo de trabalho


- **Exemplo**:

Mostra as informações de execução com o ID 9458657731 no repositório x-cmd/xx

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh action run info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtenha com `x gh action run ls`) |


### x gh action run view

Lista o resumo dos jobs de uma execução de fluxo de trabalho


- **Exemplo**:

Mostra as informações dos jobs da execução com ID 9458657731 no repositório x-cmd/xx

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh action run view|v <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtenha com `x gh action run ls`) |


### x gh action run cancel

Cancela as informações de uma execução de fluxo de trabalho


- **Exemplo**:

Cancela as informações dos jobs da execução com ID 9458657731 no repositório x-cmd/xx

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh action run cancel <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtenha com `x gh action run ls`) |


### x gh action run rerun

Reexecuta uma execução de fluxo de trabalho


- **Exemplo**:

Reexecuta as informações dos jobs da execução com ID 9458657731 no repositório x-cmd/xx

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh action run rerun <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtenha com `x gh action run ls`) |


### x gh action run browse

Abre as execuções de fluxo de trabalho no navegador


- **Exemplo**:

Abre no navegador web as informações dos jobs da execução com ID `9458657731` no repositório `x-cmd/xx`.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh action run browse|b <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtenha com `x gh action run ls`) |


### x gh action run log

Exibir o log de execuções de fluxo de trabalho


- **Exemplo**:

Ver os logs de execução para a execução com ID 9458657731 no repositório x-cmd/xx.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Uso**:

```sh
x gh action run log <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtenha com `x gh action run ls`) |
