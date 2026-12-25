---
url: /pt-pt/mod/qywx/react.md
---
# x qywx react

Escutar mensagens do WXwork e responder automaticamente conforme o modo especificado

## Exemplos

Iniciar no modo predefinido (echo), devolvendo a mensagem original

```sh
x qywx react
```

Iniciar o modo REPL interativo, executando as mensagens como comandos e devolvendo a saída

```sh
x qywx react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação está a funcionar

```sh
x qywx react --runner echo
```

## Utilização

```sh
x qywx react [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite para o reator de mensagens |
| `--runner` &lt;name&gt; |  | O modo de execução do reator |
