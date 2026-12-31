---
url: /pt-br/mod/qywx/react.md
---
# x qywx react

Ouvir mensagens do WXwork e responder automaticamente conforme o modo especificado

## Exemplo

Iniciar no modo padrão (echo), retornando a mensagem original

```sh
x qywx react
```

Iniciar o modo REPL interativo, executando as mensagens como comandos e retornando a saída

```sh
x qywx react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação está funcionando

```sh
x qywx react --runner echo
```

## Uso

```sh
x qywx react [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite para o reator de mensagens |
| `--runner` &lt;name&gt; |  | O modo de execução do reator |
