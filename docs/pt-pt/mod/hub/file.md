---
url: /pt-pt/mod/hub/file.md
---
# x hub file

Gestão de ficheiros — enviar, descarregar e visualizar ficheiros na nuvem

## Exemplos

Listar todos os ficheiros na pasta &lt;path&gt; do utilizador atual na nuvem

```sh
x hub file ls <path>
```

Ver o conteúdo do ficheiro &lt;path&gt; do utilizador &lt;username&gt; na nuvem

```sh
x hub file cat [<username>:]<path>
```

Converter a ligação https://example.com/example.txt no ficheiro na nuvem me:demo

```sh
x hub file link https://example.com/example.txt demo
```

Enviar o ficheiro local &lt;local path&gt; para a nuvem &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | Listar todos os ficheiros ou diretórios na pasta especificada do utilizador atual na nuvem, a predefinição é o diretório raiz |
| [x hub file ll](#x-hub-file-ll) | Listar todos os ficheiros ou diretórios na pasta especificada da nuvem do utilizador atual e mostrar os metadata estendidos do ficheiro em forma de tabela. |
| [x hub file cat](#x-hub-file-cat) | Ver o conteúdo do ficheiro na nuvem |
| [x hub file put](#x-hub-file-put) | Enviar um ficheiro para a nuvem, por defeito os ficheiros são privados |
| [x hub file get](#x-hub-file-get) | Descarregar ficheiros da nuvem para o computador, por defeito descarrega para o diretório atual |
| [x hub file link](#x-hub-file-link) | Converter uma ligação url num ficheiro na nuvem |
| [x hub file which](#x-hub-file-which) | Descarregar e imprimir o caminho da cache local, cache predefinida de 1 hora |
| [x hub file rm](#x-hub-file-rm) | Eliminar o ficheiro da nuvem |
| [x hub file update](#x-hub-file-update) | A atualizar o ficheiro de cache local. |


### x hub file ls

Listar todos os ficheiros ou diretórios na pasta especificada do utilizador atual na nuvem, a predefinição é o diretório raiz


- **Exemplos**:

Listar todos os ficheiros ou diretórios na pasta &lt;path&gt; do utilizador atual na nuvem

```sh
x hub file ls <path>
```

Listar recursivamente todos os ficheiros ou diretórios na pasta &lt;path&gt; do utilizador atual na nuvem e mostrar os metadata estendidos do ficheiro em forma de tabela

```sh
x hub file ls -R -l <path>
```

Listar todos os ficheiros ou diretórios no diretório raiz do utilizador atual na nuvem e mostrar os metadata estendidos do ficheiro em forma de tabela

```sh
x hub file ls -l
```

- **Utilização**:

```sh
x hub file ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o caminho da pasta |


### x hub file ll

Listar todos os ficheiros ou diretórios na pasta especificada da nuvem do utilizador atual e mostrar os metadata estendidos do ficheiro em forma de tabela.


- **Utilização**:

```sh
x hub file ll
```

### x hub file cat

Ver o conteúdo do ficheiro na nuvem


- **Utilização**:

```sh
x hub file cat <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro |


### x hub file put

Enviar um ficheiro para a nuvem, por defeito os ficheiros são privados


- **Exemplos**:

Enviar o ficheiro local example.txt para a nuvem me:example.txt e defini-lo como ficheiro público

```sh
x hub file put --public example.txt
```

Enviar o ficheiro local example.txt para a nuvem me:demo/example.txt

```sh
x hub file put example.txt demo/
```

Enviar o ficheiro local example.txt para a nuvem me:demo

```sh
x hub file put example.txt demo
```

- **Utilização**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro local |
| `#2` | Caminho do ficheiro na nuvem |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--force`, `-f` | Forçar o envio, mesmo que o ficheiro já exista |
| `--public` | Definir como ficheiro público |


### x hub file get

Descarregar ficheiros da nuvem para o computador, por defeito descarrega para o diretório atual


- **Exemplos**:

Descarregar o ficheiro da nuvem me:demo/example.txt para o ficheiro local example.txt; quando não é especificado um caminho local, a predefinição é o diretório atual

```sh
x hub file download demo/example.txt
```

Descarregar o ficheiro da nuvem me:demo/example.txt para o ficheiro local example.txt

```sh
x hub file download demo/example.txt example.txt
```

Descarregar o ficheiro da nuvem me:demo/example.txt para o ficheiro local /tmp/example.txt; se o ficheiro local já existir, será substituído

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Utilização**:

```sh
x hub file get|download <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro na nuvem |
| `#2` | Caminho do ficheiro local |


### x hub file link

Converter uma ligação url num ficheiro na nuvem


- **Exemplos**:

Converter a ligação https://example.com/example.txt no ficheiro na nuvem me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **Utilização**:

```sh
x hub file link <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar a ligação url (compatível com http/https)<br>`http://` &#124; `https://` |
| `#2` | Especificar o caminho do ficheiro na nuvem |


### x hub file which

Descarregar e imprimir o caminho da cache local, cache predefinida de 1 hora


- **Utilização**:

```sh
x hub file which <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` |  |


### x hub file rm

Eliminar o ficheiro da nuvem


- **Utilização**:

```sh
x hub file rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` |  |


### x hub file update

A atualizar o ficheiro de cache local.


- **Utilização**:

```sh
x hub file update <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O nome do ficheiro que precisa de ser atualizado. |
