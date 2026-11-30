---
url: /mod/hub/rag.md
---
# x hub rag

RAG knowledge base — search, upload, and manage personal knowledge documents

## Examples

Search the knowledge base for answers (defaults to mod + personal knowledge).

```sh
x hub rag ask <question>
```

Search only x-cmd official module docs.

```sh
x hub rag ask <question> --scope mod
```

Upload a file and index it for AI search (charges tokens).

```sh
x hub rag upload <file>
```

List uploaded knowledge base files.

```sh
x hub rag list
```

Show this month's RAG token usage.

```sh
x hub rag quota
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | Search the knowledge base for answers. Defaults to mod and personal knowledge, scope can be specified via --scope. |
| [x hub rag upload](#x-hub-rag-upload) | Upload a file and index it for AI search. Charges tokens by file size (~1 byte = 1 token). Searchable after the next AutoRAG sync cycle (up to 1 hour). Upload is rejected entirely when token quota is insufficient. |
| [x hub rag list](#x-hub-rag-list) | List uploaded personal knowledge base files (flat listing). |
| [x hub rag delete](#x-hub-rag-delete) | Delete a file or directory from the knowledge base (directories are removed recursively). Tokens already spent on indexing are not refunded. |
| [x hub rag quota](#x-hub-rag-quota) | Show this month's RAG token usage, remaining quota, and reset time. |


### x hub rag ask

Search the knowledge base for answers. Defaults to mod and personal knowledge, scope can be specified via --scope.


- **Usage**:

```sh
x hub rag ask <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The question to search for. |


### x hub rag upload

Upload a file and index it for AI search. Charges tokens by file size (~1 byte = 1 token). Searchable after the next AutoRAG sync cycle (up to 1 hour). Upload is rejected entirely when token quota is insufficient.


- **Usage**:

```sh
x hub rag upload|put <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | File path to upload. |


### x hub rag list

List uploaded personal knowledge base files (flat listing).


- **Usage**:

```sh
x hub rag list|ls
```

### x hub rag delete

Delete a file or directory from the knowledge base (directories are removed recursively). Tokens already spent on indexing are not refunded.


- **Usage**:

```sh
x hub rag delete|rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | File name or directory path to delete. |


### x hub rag quota

Show this month's RAG token usage, remaining quota, and reset time.


- **Usage**:

```sh
x hub rag quota
```