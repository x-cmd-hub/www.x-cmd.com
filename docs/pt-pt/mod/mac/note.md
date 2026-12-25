---
url: /pt-pt/mod/mac/note.md
---
# x mac note

Interface de linha de comandos para o Apple Notes


::: tip
Se tiveres problemas de permissões na primeira execução, vai a [Definições do Sistema] &gt; [Privacidade e segurança] &gt; [Automatização] e concede à tua aplicação de terminal (por exemplo, Terminal, iTerm, x, Alfred) permissão para aceder à aplicação Notas.
:::


## Exemplos

Adicionar uma nota com o nome note1

```sh
x mac note add note1
```

Abrir a nota chamada note1

```sh
x mac note open note1
```

Eliminar a nota chamada note1

```sh
x mac note rm note1
```

Listar todas as notas do Apple Notes

```sh
x mac note ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Listar todos os memorandos do Apple Notes |
| [x mac note get](#x-mac-note-get) | Obter informações detalhadas de uma nota específica |
| [x mac note open](#x-mac-note-open) | Abrir uma nota pelo nome |
| [x mac note open_new](#x-mac-note-open-new) | Abrir uma nova nota em branco |
| [x mac note add](#x-mac-note-add) | Adicionar uma nova nota |
| [x mac note add_folder](#x-mac-note-add-folder) | Adicionar uma nova pasta |
| [x mac note rm](#x-mac-note-rm) | Eliminar uma nota pelo nome |
| [x mac note rm_folder](#x-mac-note-rm-folder) | Eliminar uma pasta pelo nome |


### x mac note ls

Listar todos os memorandos do Apple Notes


- **Utilização**:

```sh
x mac note ls
```

### x mac note get

Obter informações detalhadas de uma nota específica


- **Exemplos**:

Obter informações detalhadas sobre a nota intitulada "note1"

```sh
x mac re get "note1"
```

- **Utilização**:

```sh
x mac note get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | título da nota |


### x mac note open

Abrir uma nota pelo nome


- **Exemplos**:

Abrir o memorando chamado note1

```sh
x mac note open note1
```

- **Utilização**:

```sh
x mac note open|open_note <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da nota |


### x mac note open_new

Abrir uma nova nota em branco


- **Utilização**:

```sh
x mac note open_new
```

### x mac note add

Adicionar uma nova nota


- **Exemplos**:

Adicionar um memorando chamado note1

```sh
x mac note add note1
```

Adicionar um memorando chamado note1 à pasta x-cmd

```sh
x mac note add x-cmd note1
```

Adicionar um memorando chamado note1 à subpasta mac dentro da pasta x-cmd

```sh
x mac note add x-cmd mac note1
```

- **Utilização**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta principal |
| `#2` | nome da pasta secundária |
| `#3` | nome da nota |


### x mac note add_folder

Adicionar uma nova pasta


- **Exemplos**:

Adicionar uma pasta chamada x-cmd

```sh
x mac note add_folder x-cmd
```

Adicionar uma subpasta chamada mac à pasta x-cmd

```sh
x mac note add_folder x-cmd mac
```

- **Utilização**:

```sh
x mac note add_folder <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta |
| `#2` | nome da pasta secundária |


### x mac note rm

Eliminar uma nota pelo nome


- **Exemplos**:

Eliminar o memorando chamado note1

```sh
x mac note rm note1
```

Eliminar o memorando chamado "note1" da pasta x-cmd

```sh
x mac note rm x-cmd note1
```

Eliminar o memorando note1 localizado na subpasta mac da pasta x-cmd

```sh
x mac note rm x-cmd mac note1
```

- **Utilização**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta principal |
| `#2` | nome da pasta secundária |
| `#3` | nome da nota |


### x mac note rm_folder

Eliminar uma pasta pelo nome


- **Exemplos**:

Eliminar a pasta x-cmd

```sh
x mac note rm_folder x-cmd
```

Eliminar o subdiretório mac dentro da pasta x-cmd

```sh
x mac note rm_folder x-cmd mac
```

- **Utilização**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta |
| `#2` | nome da pasta secundária |
