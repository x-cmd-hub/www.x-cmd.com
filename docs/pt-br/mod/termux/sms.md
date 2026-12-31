---
url: /pt-br/mod/termux/sms.md
---
# x termux sms

Gerenciamento de SMS no celular.

## Exemplo

enviar uma mensagem de texto

```sh
x termux sms send -n <telephone number> <content>
```

Ler e listar o conteúdo dos SMS

```sh
x termux sms ls
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | enviar uma mensagem de texto. |
| [x termux sms ls](#x-termux-sms-ls) | Ler e listar o conteúdo dos SMS (usando fzf para embelezar por padrão). |


### x termux sms send

enviar uma mensagem de texto.


- **Uso**:

```sh
x termux sms send <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo do SMS. |


### x termux sms ls

Ler e listar o conteúdo dos SMS (usando fzf para embelezar por padrão).


- **Uso**:

```sh
x termux sms ls
```