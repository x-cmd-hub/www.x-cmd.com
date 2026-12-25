---
url: /pt-pt/mod/weixin/react.md
---
# x weixin react

Escutar mensagens do WeChat e responder automaticamente conforme o modo especificado

## Exemplos

Iniciar no modo predefinido (echo), devolvendo a mensagem original

```sh
x weixin react
```

Iniciar o modo REPL interativo, executando mensagens como comandos e devolvendo a saída

```sh
x weixin react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação está a funcionar

```sh
x weixin react --runner echo
```

## Utilização

```sh
x weixin react [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite do reator de mensagens |
| `--runner` &lt;name&gt; |  | O modo de execução do reator |
