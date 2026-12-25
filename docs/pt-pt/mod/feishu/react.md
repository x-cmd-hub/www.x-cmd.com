---
url: /pt-pt/mod/feishu/react.md
---
# x feishu react

Escutar mensagens do Feishu e responder automaticamente conforme o modo especificado

## Exemplos

Iniciar no modo predefinido (eco) e devolver a mensagem original

```sh
x feishu react
```

Iniciar o modo REPL interativo, executar as mensagens como comandos e devolver a saída

```sh
x feishu react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação funciona

```sh
x feishu react --runner echo
```

## Utilização

```sh
x feishu react [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite do reator de mensagens |
| `--runner` &lt;name&gt; |  | Modo de execução do reator |
