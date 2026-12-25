---
url: /pt-pt/mod/shodan/notifier.md
---
# x shodan notifier

Gestão de notificadores

## Exemplos

Listar notificadores com interface de utilizador interativa

```sh
x shodan notifier ls
```

Listar notificadores com interface de terminal

```sh
x shodan notifier ll
```

Localizar o notificador predefinido

```sh
x shodan notifier info default
```

Remover notificador

```sh
x shodan notifier rm <notifier ID>
```

Listar todos os métodos de contacto disponíveis

```sh
x shodan notifier provider
```

Adicionar um novo notificador com método de contacto por e-mail, descrição x-cmd e envio para o endereço de e-mail x-cmd@x-cmd.com.

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | Listar notificadores com interface de utilizador interativa |
| [x shodan notifier ll](#x-shodan-notifier-ll) | Listar notificadores com interface de terminal |
| [x shodan notifier info](#x-shodan-notifier-info) | Localizar informações de gestão com base no ID |
| [x shodan notifier rm](#x-shodan-notifier-rm) | Remover notificador |
| [x shodan notifier create](#x-shodan-notifier-create) | Adicionar notificador |
| [x shodan notifier edit](#x-shodan-notifier-edit) | Editar notificador |
| [x shodan notifier provider](#x-shodan-notifier-provider) | Listar todos os métodos de contacto disponíveis |


### x shodan notifier ls

Listar notificadores com interface de utilizador interativa


- **Utilização**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

Listar notificadores com interface de terminal


- **Utilização**:

```sh
x shodan notifier ll
```

### x shodan notifier info

Localizar informações de gestão com base no ID


- **Utilização**:

```sh
x shodan notifier info
```

### x shodan notifier rm

Remover notificador


- **Utilização**:

```sh
x shodan notifier rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do notificador |


### x shodan notifier create

Adicionar notificador


- **Utilização**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | Método de notificação |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-d`, `--description` | descrição |
| `--` | Endereço de contacto |


### x shodan notifier edit

Editar notificador


- **Utilização**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

Listar todos os métodos de contacto disponíveis


- **Utilização**:

```sh
x shodan notifier provider
```