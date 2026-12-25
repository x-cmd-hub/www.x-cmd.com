---
url: /pt-pt/mod/hub/share.md
---
# x hub share

Gerir ligações de partilha de ficheiros na nuvem (por defeito, criar).

Quando o nome do ficheiro termina em .zip, o backend extrai-o automaticamente para uma partilha de vários ficheiros; caso contrário, é criada uma partilha de ficheiro único.

## Exemplos

Criar uma ligação de partilha permanente para o ficheiro na nuvem me:demo/example.txt

```sh
x hub share demo/example.txt
```

Criar uma ligação de partilha de 1 hora para o ficheiro na nuvem me:demo/example.txt

```sh
x hub share --expires 3600 demo/example.txt
```

Criar uma ligação de partilha protegida por palavra-passe para o ficheiro na nuvem me:demo/example.txt

```sh
x hub share --password <password> demo/example.txt
```

Fazer upload direto do ficheiro local ./local.txt para criar uma partilha (não entra na biblioteca de ficheiros da nuvem)

```sh
x hub share --file ./local.txt
```

Fazer upload direto de uma imagem local com album/photo.jpg como caminho de apresentação no URL

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

Criar uma ligação de partilha de vários ficheiros para um ficheiro zip na nuvem (o backend extrai automaticamente pela extensão .zip)

```sh
x hub share <path/to/archive.zip>
```

Fazer upload direto do ficheiro local site.zip e extraí-lo automaticamente para criar uma ligação de partilha de vários ficheiros

```sh
x hub share --file ./site.zip
```

Fazer upload direto de um zip, definir main.html como entrada e forçar a substituição de uma pasta existente com o mesmo nome

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Utilização

```sh
x hub share [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro na nuvem (modo de referência) |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | Listar todas as ligações de partilha |
| [x hub share rm](#x-hub-share-rm) | Eliminar uma ligação de partilha |
| [x hub share update](#x-hub-share-update) | Atualizar as definições da ligação de partilha |


### x hub share ls

Listar todas as ligações de partilha


- **Exemplos**:

Listar todas as ligações de partilha

```sh
x hub share ls
```

Listar todas as ligações de partilha em formato JSON

```sh
x hub share ls --json
```

Listar ligações de partilha no espaço especificado

```sh
x hub share ls --space <name>
```

- **Utilização**:

```sh
x hub share ls
```

### x hub share rm

Eliminar uma ligação de partilha


- **Exemplos**:

Eliminar a ligação de partilha &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **Utilização**:

```sh
x hub share rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do ficheiro |


### x hub share update

Atualizar as definições da ligação de partilha


- **Exemplos**:

Definir que a ligação de partilha &lt;fileId&gt; exige início de sessão

```sh
x hub share update --require-login <fileId>
```

Redefinir a expiração da ligação de partilha &lt;fileId&gt; para 1 hora

```sh
x hub share update --expires 3600 <fileId>
```

Definir a palavra-passe de acesso da ligação de partilha &lt;fileId&gt;

```sh
x hub share update --password <password> <fileId>
```

Remover a palavra-passe de acesso da ligação de partilha &lt;fileId&gt;

```sh
x hub share update --remove-password <fileId>
```

- **Utilização**:

```sh
x hub share update <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do ficheiro |
