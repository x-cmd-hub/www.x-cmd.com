---
url: /pt-br/mod/feishu/react.md
---
# x feishu react

Ouvir mensagens do Feishu e responder automaticamente conforme o modo especificado

## Exemplo

Iniciar no modo padrão (eco) e retornar a mensagem original

```sh
x feishu react
```

Iniciar o modo REPL interativo, executar as mensagens como comandos e retornar a saída

```sh
x feishu react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação funciona

```sh
x feishu react --runner echo
```

## Uso

```sh
x feishu react [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite do reator de mensagens |
| `--runner` &lt;name&gt; |  | Modo de execução do reator |
