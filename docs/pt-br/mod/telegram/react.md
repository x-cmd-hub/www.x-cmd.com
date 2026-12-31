---
url: /pt-br/mod/telegram/react.md
---
# x telegram react

Escutar mensagens do Telegram e responder automaticamente com base no modo especificado

## Exemplo

Iniciar no modo padrão (echo), retornando a mensagem original

```sh
x telegram react
```

Iniciar o modo REPL interativo, executando mensagens como comandos e retornando a saída

```sh
x telegram react --runner repl
```

Iniciar um serviço de eco simples para testar se a comunicação está funcionando

```sh
x telegram react --runner echo
```

## Uso

```sh
x telegram react [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tempo limite do reator de mensagens |
| `--runner` &lt;name&gt; |  | O modo de execução do reator |
