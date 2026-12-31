---
url: /pt-br/mod/weixin/react.md
---
# x weixin react

Escutar mensagens do WeChat e responder automaticamente conforme o modo especificado

## Exemplo

Iniciar no modo padrão (echo) retornando a mensagem original

```sh
x weixin react
```

Iniciar o modo REPL interativo, executando mensagens como comandos e retornando a saída

```sh
x weixin react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação está funcionando

```sh
x weixin react --runner echo
```

## Uso

```sh
x weixin react [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite do reator de mensagens |
| `--runner` &lt;name&gt; |  | O modo de execução do reator |
