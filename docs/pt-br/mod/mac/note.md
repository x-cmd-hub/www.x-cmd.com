---
url: /pt-br/mod/mac/note.md
---
# x mac note

Interface de linha de comando para o Apple Notes


::: tip
Se você enfrentar problemas de permissão na primeira execução, vá para [Ajustes do Sistema] &gt; [Privacidade e Segurança] &gt; [Automação] e conceda ao seu aplicativo de terminal (por exemplo, Terminal, iTerm, x, Alfred) permissão para acessar o app Notas.
:::


## Exemplo

Adicionar uma nota com o nome note1

```sh
x mac note add note1
```

Abrir a nota chamada note1

```sh
x mac note open note1
```

Excluir a nota chamada note1

```sh
x mac note rm note1
```

Listar todas as notas do Apple Notes

```sh
x mac note ls
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Listar todos os memorandos do Apple Notes |
| [x mac note get](#x-mac-note-get) | Obter informações detalhadas de uma nota específica |
| [x mac note open](#x-mac-note-open) | Abrir uma nota pelo nome |
| [x mac note open_new](#x-mac-note-open-new) | Abrir uma nova nota em branco |
| [x mac note add](#x-mac-note-add) | Adicionar uma nova nota |
| [x mac note add_folder](#x-mac-note-add-folder) | Adicionar uma nova pasta |
| [x mac note rm](#x-mac-note-rm) | Excluir uma nota pelo nome |
| [x mac note rm_folder](#x-mac-note-rm-folder) | Excluir uma pasta pelo nome |


### x mac note ls

Listar todos os memorandos do Apple Notes


- **Uso**:

```sh
x mac note ls
```

### x mac note get

Obter informações detalhadas de uma nota específica


- **Exemplo**:

Obter informações detalhadas sobre a nota intitulada "note1"

```sh
x mac re get "note1"
```

- **Uso**:

```sh
x mac note get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | título da nota |


### x mac note open

Abrir uma nota pelo nome


- **Exemplo**:

Abrir o memorando chamado note1

```sh
x mac note open note1
```

- **Uso**:

```sh
x mac note open|open_note <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da nota |


### x mac note open_new

Abrir uma nova nota em branco


- **Uso**:

```sh
x mac note open_new
```

### x mac note add

Adicionar uma nova nota


- **Exemplo**:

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

- **Uso**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta principal |
| `#2` | nome da pasta secundária |
| `#3` | nome da nota |


### x mac note add_folder

Adicionar uma nova pasta


- **Exemplo**:

Adicionar uma pasta chamada x-cmd

```sh
x mac note add_folder x-cmd
```

Adicionar uma subpasta chamada mac à pasta x-cmd

```sh
x mac note add_folder x-cmd mac
```

- **Uso**:

```sh
x mac note add_folder <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta |
| `#2` | nome da pasta secundária |


### x mac note rm

Excluir uma nota pelo nome


- **Exemplo**:

Excluir o memorando chamado note1

```sh
x mac note rm note1
```

Excluir o memorando chamado "note1" da pasta x-cmd

```sh
x mac note rm x-cmd note1
```

Excluir o memorando note1 localizado na subpasta mac da pasta x-cmd

```sh
x mac note rm x-cmd mac note1
```

- **Uso**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta principal |
| `#2` | nome da pasta secundária |
| `#3` | nome da nota |


### x mac note rm_folder

Excluir uma pasta pelo nome


- **Exemplo**:

Excluir a pasta x-cmd

```sh
x mac note rm_folder x-cmd
```

Excluir o subdiretório mac dentro da pasta x-cmd

```sh
x mac note rm_folder x-cmd mac
```

- **Uso**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da pasta |
| `#2` | nome da pasta secundária |
