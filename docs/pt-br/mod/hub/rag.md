---
url: /pt-br/mod/hub/rag.md
---
# x hub rag

Base de conhecimento RAG — pesquisar, enviar e gerenciar documentos pessoais de conhecimento

## Exemplo

Pesquisar respostas na base de conhecimento (por padrão mod + conhecimento pessoal).

```sh
x hub rag ask <question>
```

Pesquisar apenas na documentação oficial dos módulos x-cmd.

```sh
x hub rag ask <question> --scope mod
```

Enviar um arquivo e indexá-lo para busca com IA (consome tokens).

```sh
x hub rag upload <file>
```

Listar os arquivos enviados para a base de conhecimento.

```sh
x hub rag list
```

Mostrar o uso de tokens RAG deste mês.

```sh
x hub rag quota
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | Pesquisar respostas na base de conhecimento. Por padrão pesquisa em mod e no conhecimento pessoal; o escopo pode ser especificado com --scope. |
| [x hub rag upload](#x-hub-rag-upload) | Enviar um arquivo e indexá-lo para busca com IA. Consome tokens com base no tamanho do arquivo (~1 byte = 1 token). Fica pesquisável após o próximo ciclo de sincronização do AutoRAG (até 1 hora). O envio é totalmente rejeitado quando a cota de tokens é insuficiente. |
| [x hub rag list](#x-hub-rag-list) | Listar os arquivos enviados para a base de conhecimento pessoal (listagem simples). |
| [x hub rag delete](#x-hub-rag-delete) | Excluir um arquivo ou diretório da base de conhecimento (os diretórios são removidos recursivamente). Os tokens já gastos na indexação não são reembolsados. |
| [x hub rag quota](#x-hub-rag-quota) | Mostrar o uso de tokens RAG deste mês, a quota restante e a hora de reinício. |


### x hub rag ask

Pesquisar respostas na base de conhecimento. Por padrão pesquisa em mod e no conhecimento pessoal; o escopo pode ser especificado com --scope.


- **Uso**:

```sh
x hub rag ask <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A pergunta a pesquisar. |


### x hub rag upload

Enviar um arquivo e indexá-lo para busca com IA. Consome tokens com base no tamanho do arquivo (~1 byte = 1 token). Fica pesquisável após o próximo ciclo de sincronização do AutoRAG (até 1 hora). O envio é totalmente rejeitado quando a cota de tokens é insuficiente.


- **Uso**:

```sh
x hub rag upload|put <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo a enviar. |


### x hub rag list

Listar os arquivos enviados para a base de conhecimento pessoal (listagem simples).


- **Uso**:

```sh
x hub rag list|ls
```

### x hub rag delete

Excluir um arquivo ou diretório da base de conhecimento (os diretórios são removidos recursivamente). Os tokens já gastos na indexação não são reembolsados.


- **Uso**:

```sh
x hub rag delete|rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do arquivo ou caminho do diretório a excluir. |


### x hub rag quota

Mostrar o uso de tokens RAG deste mês, a quota restante e a hora de reinício.


- **Uso**:

```sh
x hub rag quota
```