---
url: /pt-pt/mod/telegram/react.md
---
# x telegram react

Escutar mensagens do Telegram e responder automaticamente com base no modo especificado

## Exemplos

Iniciar no modo predefinido (echo), devolvendo a mensagem original

```sh
x telegram react
```

Iniciar o modo REPL interativo, executando mensagens como comandos e devolvendo a saída

```sh
x telegram react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação está a funcionar

```sh
x telegram react --runner echo
```

## Utilização

```sh
x telegram react [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite do reator de mensagens |
| `--runner` &lt;name&gt; |  | O modo de execução do reator |
