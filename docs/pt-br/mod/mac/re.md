---
url: /pt-br/mod/mac/re.md
---
# x mac re

Uma CLI para gerenciar os lembretes do Apple


::: tip
Se você enfrentar problemas de permissão na primeira execução, vá para [Ajustes do Sistema] &gt; [Privacidade e Segurança] &gt; [Automação] e conceda ao seu aplicativo de terminal (por exemplo, Terminal, iTerm, x, Alfred) permissão para acessar o app Lembretes.
:::


## Exemplo

Adicionar um lembrete chamado "Buy milk" às 18:00 de 25 de junho de 2025

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

Marcar o lembrete chamado "Buy milk" como concluído

```sh
x mac re comp "Buy milk"
```

Atualizar o lembrete "Buy milk" para "Buy milk,egg" e alterar o horário para 19:00 de 25 de junho de 2025

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

Listar todos os lembretes

```sh
x mac re ls
```

Obter as informações detalhadas do lembrete chamado "Buy milk"

```sh
x mac re get "Buy milk"
```

Remover o lembrete chamado "Buy milk"

```sh
x mac re rm "Buy milk"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | Listar todos os lembretes |
| [x mac re add](#x-mac-re-add) | Adicionar um novo lembrete |
| [x mac re comp](#x-mac-re-comp) | Marcar um lembrete específico como concluído |
| [x mac re rm](#x-mac-re-rm) | Remover um lembrete específico |
| [x mac re update](#x-mac-re-update) | Atualizar o título ou a hora de um lembrete |
| [x mac re get](#x-mac-re-get) | Obter informações detalhadas de um lembrete específico |


### x mac re ls

Listar todos os lembretes


- **Uso**:

```sh
x mac re ls
```

### x mac re add

Adicionar um novo lembrete


- **Exemplo**:

Adicionar um lembrete intitulado "Buy milk" às 18:00 de 25 de junho de 2025

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **Uso**:

```sh
x mac re add <#1> <#2> <#3>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Título do lembrete |
| `#2` | Data (ex. 2025-06-24) |
| `#3` | Hora (ex. 09:30) |


### x mac re comp

Marcar um lembrete específico como concluído


- **Exemplo**:

Marcar como concluído o lembrete intitulado "Buy milk"

```sh
x mac re comp "Buy milk"
```

- **Uso**:

```sh
x mac re comp|complete <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Título do lembrete |


### x mac re rm

Remover um lembrete específico


- **Exemplo**:

Remover o lembrete intitulado "Buy milk"

```sh
x mac re rm "Buy milk"
```

- **Uso**:

```sh
x mac re rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Título do lembrete |


### x mac re update

Atualizar o título ou a hora de um lembrete


- **Exemplo**:

Atualizar o lembrete "Buy milk" para "Buy milk,egg" e alterar a hora para as 19:00 de 25 de junho de 2025

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **Uso**:

```sh
x mac re update <#1> <#2> <#3>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Título original do lembrete |
| `#2` | Novo título do lembrete |
| `#3` | Data e hora (ex. 2025-06-24 20:30) |


### x mac re get

Obter informações detalhadas de um lembrete específico


- **Exemplo**:

Recuperar as informações detalhadas do lembrete chamado "Buy milk"

```sh
x mac re get "Buy milk"
```

- **Uso**:

```sh
x mac re get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Título do lembrete |
