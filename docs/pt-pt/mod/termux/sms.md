---
url: /pt-pt/mod/termux/sms.md
---
# x termux sms

Gestão de SMS no telemóvel.

## Exemplos

enviar uma mensagem de texto

```sh
x termux sms send -n <telephone number> <content>
```

Ler e listar o conteúdo dos SMS

```sh
x termux sms ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | enviar uma mensagem de texto. |
| [x termux sms ls](#x-termux-sms-ls) | Ler e listar o conteúdo dos SMS (usando fzf para embelezar por defeito). |


### x termux sms send

enviar uma mensagem de texto.


- **Utilização**:

```sh
x termux sms send <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo do SMS. |


### x termux sms ls

Ler e listar o conteúdo dos SMS (usando fzf para embelezar por defeito).


- **Utilização**:

```sh
x termux sms ls
```