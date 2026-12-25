---
url: /pt-pt/mod/lms/chat.md
---
# x lms chat

Conversar com o LM Studio

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | Enviar um pedido |


### x lms chat request

Enviar um pedido


- **Utilização**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | O conteúdo dos parâmetros será unido por espaços e enviado à IA como uma pergunta |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | Controla a diversidade dos resultados gerados pelo modelo, com um valor maior ou igual a 0; quanto maior a temperatura, mais aleatório será o modelo |
| `--seed` |  | Controla a reprodutibilidade da tarefa. Passar a mesma seed e os mesmos parâmetros de tarefa deve produzir os mesmos resultados, mas estes podem diferir em casos raros. Se não for especificada nenhuma seed, será gerada uma para ti. |
| `--maxtoken` |  | Controla o comprimento máximo em tokens da resposta do modelo |
| `--jina` |  | Através do jina reader, enviar o conteúdo da página web como contexto para a IA |
| `--ddgo` |  | Enviar o conteúdo da pesquisa ddgo como contexto para a IA |
| `--tldr` |  | Enviar o conteúdo do tldr como contexto para a IA |
| `--eval` |  | Enviar os resultados da execução do comando como contexto para a IA |
| `-e` |  | Enviar o valor da variável como contexto para a IA |
| `--file`, `-f` |  | Enviar o conteúdo do ficheiro como contexto para a IA |
| `--kv` |  | Enviar pares chave-valor como contexto para a IA |
| `--session` |  | Especificar o valor da sessão |
| `--minion` |  | Especificar o ficheiro minion |
| `--history`, `-n` |  | Especificar o número de entradas do histórico usadas como contexto |
| `--model` |  | Especificar o modelo de IA |
| `-p`, `--pipe` |  | Especificar que o conteúdo do pipe deve ser usado |
| `--tool`, `--allowed-tools` |  | Lista de nomes de ferramentas permitidos separados por vírgulas (por exemplo, "writefile,writefile,shcmd") |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-P`, `--nopipe` | Especificar que o conteúdo do pipe não deve ser usado |
| `-c` | Confirmar antes de enviar o conteúdo do pedido para a IA |
| `--edit` | Editar o conteúdo do pedido no terminal |
| `--question` | Conteúdo do pedido |
| `--reasoning` | Mostrar o processo de raciocínio da IA |
| `--no-reasoning` | Não mostrar o processo de raciocínio da IA, ativado por defeito |
| `--stream` | Usar saída em streaming, ativado por defeito |
| `--no-stream` | Não usar saída em streaming |
| `--require-question` | Não permitir conteúdo de pedido vazio |
| `--start-with-repl` | Iniciar no modo REPL antes de enviar o pedido |
| `--end-with-repl` | Iniciar no modo REPL após enviar o pedido (comportamento predefinido no modo interativo) |
| `--start-without-repl` | Iniciar sem o modo REPL antes de enviar o pedido |
| `--end-without-repl` | Terminar sem o modo REPL após enviar o pedido |
| `--without-repl` | Não iniciar o modo REPL |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Utilização**:

```sh
x lms chat request request
```