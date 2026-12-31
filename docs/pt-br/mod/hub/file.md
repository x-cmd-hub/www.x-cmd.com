---
url: /pt-br/mod/hub/file.md
---
# x hub file

Gerenciamento de arquivos — enviar, baixar e visualizar arquivos na nuvem

## Exemplo

Listar todos os arquivos na pasta &lt;path&gt; do usuário atual na nuvem

```sh
x hub file ls <path>
```

Ver o conteúdo do arquivo &lt;path&gt; do usuário &lt;username&gt; na nuvem

```sh
x hub file cat [<username>:]<path>
```

Converter o link https://example.com/example.txt em arquivo na nuvem me:demo

```sh
x hub file link https://example.com/example.txt demo
```

Enviar o arquivo local &lt;local path&gt; para a nuvem &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | Listar todos os arquivos ou diretórios na pasta especificada do usuário atual na nuvem, o padrão é o diretório raiz |
| [x hub file ll](#x-hub-file-ll) | Listar todos os arquivos ou diretórios na pasta especificada da nuvem do usuário atual e exibir os metadados estendidos do arquivo em forma de tabela. |
| [x hub file cat](#x-hub-file-cat) | Ver o conteúdo do arquivo na nuvem |
| [x hub file put](#x-hub-file-put) | Enviar um arquivo para a nuvem, o padrão são arquivos privados |
| [x hub file get](#x-hub-file-get) | Baixar arquivos da nuvem para o local, por padrão baixa para o diretório atual |
| [x hub file link](#x-hub-file-link) | Converter um link url em um arquivo na nuvem |
| [x hub file which](#x-hub-file-which) | Baixar e imprimir o caminho do cache local, cache padrão de 1 hora |
| [x hub file rm](#x-hub-file-rm) | Excluir o arquivo da nuvem |
| [x hub file update](#x-hub-file-update) | Atualizando o arquivo de cache local. |


### x hub file ls

Listar todos os arquivos ou diretórios na pasta especificada do usuário atual na nuvem, o padrão é o diretório raiz


- **Exemplo**:

Listar todos os arquivos ou diretórios na pasta &lt;path&gt; do usuário atual na nuvem

```sh
x hub file ls <path>
```

Listar recursivamente todos os arquivos ou diretórios na pasta &lt;path&gt; do usuário atual na nuvem e exibir os metadados estendidos do arquivo em forma de tabela

```sh
x hub file ls -R -l <path>
```

Listar todos os arquivos ou diretórios no diretório raiz do usuário atual na nuvem e exibir os metadados estendidos do arquivo em forma de tabela

```sh
x hub file ls -l
```

- **Uso**:

```sh
x hub file ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o caminho da pasta |


### x hub file ll

Listar todos os arquivos ou diretórios na pasta especificada da nuvem do usuário atual e exibir os metadados estendidos do arquivo em forma de tabela.


- **Uso**:

```sh
x hub file ll
```

### x hub file cat

Ver o conteúdo do arquivo na nuvem


- **Uso**:

```sh
x hub file cat <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo |


### x hub file put

Enviar um arquivo para a nuvem, o padrão são arquivos privados


- **Exemplo**:

Enviar o arquivo local example.txt para a nuvem me:example.txt e defini-lo como arquivo público

```sh
x hub file put --public example.txt
```

Enviar o arquivo local example.txt para a nuvem me:demo/example.txt

```sh
x hub file put example.txt demo/
```

Enviar o arquivo local example.txt para a nuvem me:demo

```sh
x hub file put example.txt demo
```

- **Uso**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo local |
| `#2` | Caminho do arquivo na nuvem |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--force`, `-f` | Forçar o envio, mesmo que o arquivo já exista |
| `--public` | Definir como arquivo público |


### x hub file get

Baixar arquivos da nuvem para o local, por padrão baixa para o diretório atual


- **Exemplo**:

Baixar o arquivo da nuvem me:demo/example.txt para o arquivo local example.txt, quando nenhum caminho local é especificado, o padrão é o diretório atual

```sh
x hub file download demo/example.txt
```

Baixar o arquivo da nuvem me:demo/example.txt para o arquivo local example.txt

```sh
x hub file download demo/example.txt example.txt
```

Baixar o arquivo da nuvem me:demo/example.txt para o arquivo local /tmp/example.txt, se o arquivo local já existir, ele será sobrescrito

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Uso**:

```sh
x hub file get|download <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo na nuvem |
| `#2` | Caminho do arquivo local |


### x hub file link

Converter um link url em um arquivo na nuvem


- **Exemplo**:

Converter o link https://example.com/example.txt em arquivo na nuvem me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **Uso**:

```sh
x hub file link <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o link url (suporta http/https)<br>`http://` &#124; `https://` |
| `#2` | Especificar o caminho do arquivo na nuvem |


### x hub file which

Baixar e imprimir o caminho do cache local, cache padrão de 1 hora


- **Uso**:

```sh
x hub file which <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` |  |


### x hub file rm

Excluir o arquivo da nuvem


- **Uso**:

```sh
x hub file rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` |  |


### x hub file update

Atualizando o arquivo de cache local.


- **Uso**:

```sh
x hub file update <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do arquivo que precisa ser atualizado. |
