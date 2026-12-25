---
url: /pt-pt/mod/gh/run.md
---
# x gh run

atalho para `x gh action run`

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh run ls](#x-gh-run-ls) | A interface interativa mostra informações de execuções de fluxo de trabalho |
| [x gh run ll](#x-gh-run-ll) | Lista as informações de execuções de fluxo de trabalho num repositório. |
| [x gh run info](#x-gh-run-info) | Obter informações de execução do fluxo de trabalho |
| [x gh run view](#x-gh-run-view) | Lista o resumo dos jobs de uma execução de fluxo de trabalho |
| [x gh run cancel](#x-gh-run-cancel) | Cancela as informações de uma execução de fluxo de trabalho |
| [x gh run rerun](#x-gh-run-rerun) | Reexecuta uma execução de fluxo de trabalho |
| [x gh run browse](#x-gh-run-browse) | Abre as execuções de fluxo de trabalho no navegador |
| [x gh run log](#x-gh-run-log) | Mostrar o log de execuções de fluxo de trabalho |


### x gh run ls

A interface interativa mostra informações de execuções de fluxo de trabalho


- **Exemplos**:

Tabela interativa que mostra os fluxos de trabalho do repositório x-cmd/xx

```sh
x gh action run ls -r x-cmd/xx
```

- **Utilização**:

```sh
x gh run ls
```

### x gh run ll

Lista as informações de execuções de fluxo de trabalho num repositório.


- **Exemplos**:

Tabela de terminal que mostra os fluxos de trabalho do repositório x-cmd/xx

```sh
x gh action run ll -r x-cmd/xx
```

- **Utilização**:

```sh
x gh run ll
```

### x gh run info

Obter informações de execução do fluxo de trabalho


- **Exemplos**:

Mostra as informações de execução com o ID 9458657731 no repositório x-cmd/xx

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Utilização**:

```sh
x gh run info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtém com `x gh action run ls`) |


### x gh run view

Lista o resumo dos jobs de uma execução de fluxo de trabalho


- **Exemplos**:

Mostra as informações dos jobs da execução com ID 9458657731 no repositório x-cmd/xx

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Utilização**:

```sh
x gh run view|v <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtém com `x gh action run ls`) |


### x gh run cancel

Cancela as informações de uma execução de fluxo de trabalho


- **Exemplos**:

Cancela as informações dos jobs da execução com ID 9458657731 no repositório x-cmd/xx

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Utilização**:

```sh
x gh run cancel <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtém com `x gh action run ls`) |


### x gh run rerun

Reexecuta uma execução de fluxo de trabalho


- **Exemplos**:

Reexecuta as informações dos jobs da execução com ID 9458657731 no repositório x-cmd/xx

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Utilização**:

```sh
x gh run rerun <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtém com `x gh action run ls`) |


### x gh run browse

Abre as execuções de fluxo de trabalho no navegador


- **Exemplos**:

Abre no navegador web as informações dos jobs da execução com ID `9458657731` no repositório `x-cmd/xx`.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Utilização**:

```sh
x gh run browse|b <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtém com `x gh action run ls`) |


### x gh run log

Mostrar o log de execuções de fluxo de trabalho


- **Exemplos**:

Ver os logs de execução para a execução com ID 9458657731 no repositório x-cmd/xx.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Utilização**:

```sh
x gh run log <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de execução (obtém com `x gh action run ls`) |
