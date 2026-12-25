---
url: /pt-pt/mod/feishu/group.md
---
# x feishu group

Listar os grupos do Feishu, obter informações do grupo e dos membros

## Exemplos

Listar os grupos do Feishu

```sh
x feishu group ls
```

Obter informações do grupo especificado

```sh
x feishu group info --chatid <chat_id>
```

Listar grupos em formato JSON

```sh
x feishu group ls --json
```

Listar os membros do grupo especificado

```sh
x feishu group member ls --chatid <chat_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | Listar os grupos do Feishu |
| [x feishu group info](#x-feishu-group-info) | Obter informações básicas do grupo especificado |
| [x feishu group member](#x-feishu-group-member) | Listar os membros do grupo especificado |


### x feishu group ls

Listar os grupos do Feishu


- **Exemplos**:

Listar todos os grupos do Feishu

```sh
x feishu group ls
```

Listar grupos em formato JSON

```sh
x feishu group ls --json
```

Ordenar por data de criação ascendente

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **Utilização**:

```sh
x feishu group ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--sort` &lt;type&gt; | Tipo de ordenação |
| `--page` &lt;size&gt; | Tamanho da página |
| `--json` | Mostrar em formato JSON |


### x feishu group info

Obter informações básicas do grupo especificado


- **Exemplos**:

Obter informações do grupo especificado

```sh
x feishu group info --chatid <chat_id>
```

Obter informações do grupo em formato JSON

```sh
x feishu group info --chatid <chat_id> --json
```

- **Utilização**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | chat_id do grupo (pode ser obtido via `x feishu group ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Mostrar em formato JSON |


### x feishu group member

Listar os membros do grupo especificado


- **Exemplos**:

Listar os membros do grupo especificado

```sh
x feishu group member ls --chatid <chat_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | Listar os membros do grupo especificado |


### x feishu group member ls

Listar os membros do grupo especificado


- **Exemplos**:

Listar os membros do chat_id de grupo especificado

```sh
x feishu group member ls --chatid <chat_id>
```

Listar os membros do grupo em formato JSON

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **Utilização**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | chat_id do grupo (pode ser obtido via `x feishu group ls`) |
| `--page` &lt;size&gt; |  | Tamanho da página (máx. 100) |
| `--id-type` &lt;type&gt; |  | Tipo de ID de membro (open_id / union_id / user_id, predefinição open_id) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Mostrar em formato JSON |
