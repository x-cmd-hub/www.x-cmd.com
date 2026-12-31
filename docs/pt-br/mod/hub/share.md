---
url: /pt-br/mod/hub/share.md
---
# x hub share

Gerenciar links de compartilhamento de arquivos na nuvem (por padrão, criar).

Quando o nome do arquivo termina em .zip, o backend o extrai automaticamente em um compartilhamento de vários arquivos; caso contrário, é criado um compartilhamento de arquivo único.

## Exemplo

Criar um link de compartilhamento permanente para o arquivo na nuvem me:demo/example.txt

```sh
x hub share demo/example.txt
```

Criar um link de compartilhamento de 1 hora para o arquivo na nuvem me:demo/example.txt

```sh
x hub share --expires 3600 demo/example.txt
```

Criar um link de compartilhamento protegido por senha para o arquivo na nuvem me:demo/example.txt

```sh
x hub share --password <password> demo/example.txt
```

Fazer upload direto do arquivo local ./local.txt para criar um compartilhamento (não entra na biblioteca de arquivos da nuvem)

```sh
x hub share --file ./local.txt
```

Fazer upload direto de uma imagem local com album/photo.jpg como caminho de exibição na URL

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

Criar um link de compartilhamento de vários arquivos para um arquivo zip na nuvem (o backend extrai automaticamente pela extensão .zip)

```sh
x hub share <path/to/archive.zip>
```

Fazer upload direto do arquivo local site.zip e extraí-lo automaticamente para criar um link de compartilhamento de vários arquivos

```sh
x hub share --file ./site.zip
```

Fazer upload direto de um zip, definir main.html como entrada e forçar a substituição de uma pasta existente com o mesmo nome

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Uso

```sh
x hub share [SUB_COMMAND] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo na nuvem (modo de referência) |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | Listar todos os links de compartilhamento |
| [x hub share rm](#x-hub-share-rm) | Excluir um link de compartilhamento |
| [x hub share update](#x-hub-share-update) | Atualizar configurações do link de compartilhamento |


### x hub share ls

Listar todos os links de compartilhamento


- **Exemplo**:

Listar todos os links de compartilhamento

```sh
x hub share ls
```

Listar todos os links de compartilhamento em formato JSON

```sh
x hub share ls --json
```

Listar links de compartilhamento no espaço especificado

```sh
x hub share ls --space <name>
```

- **Uso**:

```sh
x hub share ls
```

### x hub share rm

Excluir um link de compartilhamento


- **Exemplo**:

Excluir o link de compartilhamento &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **Uso**:

```sh
x hub share rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do arquivo |


### x hub share update

Atualizar configurações do link de compartilhamento


- **Exemplo**:

Definir que o link de compartilhamento &lt;fileId&gt; exige login

```sh
x hub share update --require-login <fileId>
```

Redefinir a expiração do link de compartilhamento &lt;fileId&gt; para 1 hora

```sh
x hub share update --expires 3600 <fileId>
```

Definir a senha de acesso do link de compartilhamento &lt;fileId&gt;

```sh
x hub share update --password <password> <fileId>
```

Remover a senha de acesso do link de compartilhamento &lt;fileId&gt;

```sh
x hub share update --remove-password <fileId>
```

- **Uso**:

```sh
x hub share update <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do arquivo |
