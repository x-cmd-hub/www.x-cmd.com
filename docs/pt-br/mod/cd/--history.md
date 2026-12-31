---
url: /pt-br/mod/cd/--history.md
---
# x cd --history

Gerenciamento de histórico

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | Listar todos os caminhos do histórico |
| [x cd --history top](#x-cd-history-top) | Adicionar o caminho especificado ao topo do histórico |
| [x cd --history rm](#x-cd-history-rm) | Excluir o caminho especificado do histórico |
| [x cd --history head](#x-cd-history-head) | Imprimir as primeiras linhas do histórico na saída padrão |
| [x cd --history clear](#x-cd-history-clear) | Limpar o histórico |
| [x cd --history trim](#x-cd-history-trim) | Aparar o histórico, removendo registros de caminho inválidos |
| [x cd --history which](#x-cd-history-which) | Obter o local atual do arquivo de histórico |


### x cd --history ls

Listar todos os caminhos do histórico


- **Uso**:

```sh
x cd --history ls
```

### x cd --history top

Adicionar o caminho especificado ao topo do histórico


- **Uso**:

```sh
x cd --history top <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório |


### x cd --history rm

Excluir o caminho especificado do histórico


- **Uso**:

```sh
x cd --history rm <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Caminho do diretório |


### x cd --history head

Imprimir as primeiras linhas do histórico na saída padrão


- **Uso**:

```sh
x cd --history head <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Linhas |


### x cd --history clear

Limpar o histórico


- **Uso**:

```sh
x cd --history clear
```

### x cd --history trim

Aparar o histórico, removendo registros de caminho inválidos


- **Uso**:

```sh
x cd --history trim
```

### x cd --history which

Obter o local atual do arquivo de histórico


- **Uso**:

```sh
x cd --history which
```