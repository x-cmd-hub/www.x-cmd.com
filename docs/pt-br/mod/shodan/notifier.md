---
url: /pt-br/mod/shodan/notifier.md
---
# x shodan notifier

Gerenciamento de notificadores

## Exemplo

Listar notificadores com interface de usuário interativa

```sh
x shodan notifier ls
```

Listar notificadores com interface de terminal

```sh
x shodan notifier ll
```

Localizar o notificador padrão

```sh
x shodan notifier info default
```

Remover notificador

```sh
x shodan notifier rm <notifier ID>
```

Listar todos os métodos de contato disponíveis

```sh
x shodan notifier provider
```

Adicionar um novo notificador com método de contato por e-mail, descrição x-cmd e envio para o endereço de e-mail x-cmd@x-cmd.com.

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | Listar notificadores com interface de usuário interativa |
| [x shodan notifier ll](#x-shodan-notifier-ll) | Listar notificadores com interface de terminal |
| [x shodan notifier info](#x-shodan-notifier-info) | Localizar informações de gerenciamento com base no ID |
| [x shodan notifier rm](#x-shodan-notifier-rm) | Remover notificador |
| [x shodan notifier create](#x-shodan-notifier-create) | Adicionar notificador |
| [x shodan notifier edit](#x-shodan-notifier-edit) | Editar notificador |
| [x shodan notifier provider](#x-shodan-notifier-provider) | Listar todos os métodos de contato disponíveis |


### x shodan notifier ls

Listar notificadores com interface de usuário interativa


- **Uso**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

Listar notificadores com interface de terminal


- **Uso**:

```sh
x shodan notifier ll
```

### x shodan notifier info

Localizar informações de gerenciamento com base no ID


- **Uso**:

```sh
x shodan notifier info
```

### x shodan notifier rm

Remover notificador


- **Uso**:

```sh
x shodan notifier rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do notificador |


### x shodan notifier create

Adicionar notificador


- **Uso**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | Método de notificação |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-d`, `--description` | descrição |
| `--` | Endereço de contato |


### x shodan notifier edit

Editar notificador


- **Uso**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

Listar todos os métodos de contato disponíveis


- **Uso**:

```sh
x shodan notifier provider
```