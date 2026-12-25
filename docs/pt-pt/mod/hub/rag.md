---
url: /pt-pt/mod/hub/rag.md
---
# x hub rag

Base de conhecimento RAG — pesquisar, enviar e gerir documentos pessoais de conhecimento

## Exemplos

Pesquisar respostas na base de conhecimento (por defeito mod + conhecimento pessoal).

```sh
x hub rag ask <question>
```

Pesquisar apenas na documentação oficial dos módulos x-cmd.

```sh
x hub rag ask <question> --scope mod
```

Enviar um ficheiro e indexá-lo para pesquisa com IA (consome tokens).

```sh
x hub rag upload <file>
```

Listar os ficheiros enviados para a base de conhecimento.

```sh
x hub rag list
```

Mostrar a utilização de tokens RAG deste mês.

```sh
x hub rag quota
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | Pesquisar respostas na base de conhecimento. Por defeito, pesquisa em mod e no conhecimento pessoal; o âmbito pode ser especificado com --scope. |
| [x hub rag upload](#x-hub-rag-upload) | Enviar um ficheiro e indexá-lo para pesquisa com IA. Consome tokens com base no tamanho do ficheiro (~1 byte = 1 token). Fica pesquisável após o próximo ciclo de sincronização do AutoRAG (até 1 hora). O envio é totalmente rejeitado quando a quota de tokens é insuficiente. |
| [x hub rag list](#x-hub-rag-list) | Listar os ficheiros enviados para a base de conhecimento pessoal (listagem simples). |
| [x hub rag delete](#x-hub-rag-delete) | Eliminar um ficheiro ou diretório da base de conhecimento (os diretórios são removidos recursivamente). Os tokens já gastos na indexação não são reembolsados. |
| [x hub rag quota](#x-hub-rag-quota) | Mostrar a utilização de tokens RAG deste mês, a quota restante e a hora de reposição. |


### x hub rag ask

Pesquisar respostas na base de conhecimento. Por defeito, pesquisa em mod e no conhecimento pessoal; o âmbito pode ser especificado com --scope.


- **Utilização**:

```sh
x hub rag ask <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A pergunta a pesquisar. |


### x hub rag upload

Enviar um ficheiro e indexá-lo para pesquisa com IA. Consome tokens com base no tamanho do ficheiro (~1 byte = 1 token). Fica pesquisável após o próximo ciclo de sincronização do AutoRAG (até 1 hora). O envio é totalmente rejeitado quando a quota de tokens é insuficiente.


- **Utilização**:

```sh
x hub rag upload|put <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro a enviar. |


### x hub rag list

Listar os ficheiros enviados para a base de conhecimento pessoal (listagem simples).


- **Utilização**:

```sh
x hub rag list|ls
```

### x hub rag delete

Eliminar um ficheiro ou diretório da base de conhecimento (os diretórios são removidos recursivamente). Os tokens já gastos na indexação não são reembolsados.


- **Utilização**:

```sh
x hub rag delete|rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do ficheiro ou caminho do diretório a eliminar. |


### x hub rag quota

Mostrar a utilização de tokens RAG deste mês, a quota restante e a hora de reposição.


- **Utilização**:

```sh
x hub rag quota
```