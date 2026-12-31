---
url: /pt-br/mod/lms/chat.md
---
# x lms chat

Conversar com o LM Studio

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | Enviar uma requisição |


### x lms chat request

Enviar uma requisição


- **Uso**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | O conteúdo dos parâmetros será unido por espaços e enviado à IA como uma pergunta |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | Controla a diversidade dos resultados gerados pelo modelo, com um valor maior ou igual a 0; quanto maior a temperatura, mais aleatório será o modelo |
| `--seed` |  | Controla a reprodutibilidade da tarefa. Passar a mesma seed e os mesmos parâmetros de tarefa deve produzir os mesmos resultados, mas pode diferir em casos raros. Se nenhuma seed for especificada, uma será gerada para você. |
| `--maxtoken` |  | Controla o comprimento máximo em tokens da resposta do modelo |
| `--jina` |  | Pelo jina reader, enviar o conteúdo da página web como contexto para a IA |
| `--ddgo` |  | Enviar o conteúdo da busca ddgo como contexto para a IA |
| `--tldr` |  | Enviar o conteúdo do tldr como contexto para a IA |
| `--eval` |  | Enviar os resultados da execução do comando como contexto para a IA |
| `-e` |  | Enviar o valor da variável como contexto para a IA |
| `--file`, `-f` |  | Enviar o conteúdo do arquivo como contexto para a IA |
| `--kv` |  | Enviar pares chave-valor como contexto para a IA |
| `--session` |  | Especificar o valor da sessão |
| `--minion` |  | Especificar o arquivo minion |
| `--history`, `-n` |  | Especificar o número de entradas do histórico usadas como contexto |
| `--model` |  | Especificar o modelo de IA |
| `-p`, `--pipe` |  | Especificar que o conteúdo do pipe deve ser usado |
| `--tool`, `--allowed-tools` |  | Lista de nomes de ferramentas permitidos separados por vírgulas (por exemplo, "writefile,writefile,shcmd") |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-P`, `--nopipe` | Especificar que o conteúdo do pipe não deve ser usado |
| `-c` | Confirmar antes de enviar o conteúdo da solicitação para a IA |
| `--edit` | Editar o conteúdo da solicitação no terminal |
| `--question` | Conteúdo da solicitação |
| `--reasoning` | Mostrar o processo de raciocínio da IA |
| `--no-reasoning` | Não mostrar o processo de raciocínio da IA, ativado por padrão |
| `--stream` | Usar saída em streaming, ativado por padrão |
| `--no-stream` | Não usar saída em streaming |
| `--require-question` | Não permitir conteúdo de solicitação vazio |
| `--start-with-repl` | Iniciar no modo REPL antes de enviar a solicitação |
| `--end-with-repl` | Iniciar no modo REPL após enviar a solicitação (comportamento padrão no modo interativo) |
| `--start-without-repl` | Iniciar sem o modo REPL antes de enviar a solicitação |
| `--end-without-repl` | Encerrar sem o modo REPL após enviar a solicitação |
| `--without-repl` | Não iniciar o modo REPL |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Uso**:

```sh
x lms chat request request
```