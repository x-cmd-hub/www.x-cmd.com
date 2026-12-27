---
url: /pt-pt/mod/nanorc.md
---
# x nanorc

Configuração com um clique para o realce de sintaxe do nano (126 tipos de arquivo) e as configurações recomendadas. Ative, atualize ou remova rapidamente


::: tip Aliases de comandos para entrada rápida:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## Exemplos

Configurar o editor nano com realce de sintaxe

```sh
x nanorc setup
```

Remover a configuração do nano

```sh
x nanorc tdown
```

Listar os arquivos de sintaxe instalados

```sh
x nanorc ls
```

Atualizar os arquivos de sintaxe para a versão mais recente

```sh
x nanorc update
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | Configurar o realce de sintaxe e a configuração do nano |
| [x nanorc tdown](#x-nanorc-tdown) | Remover a configuração do nano e os arquivos de realce de sintaxe |
| [x nanorc update](#x-nanorc-update) | Atualizar os arquivos de realce de sintaxe do nano para a versão mais recente |
| [x nanorc ls](#x-nanorc-ls) | Listar os arquivos de realce de sintaxe do nano instalados |
| [x nanorc status](#x-nanorc-status) | Mostrar o status e o conteúdo da configuração do nano |


### x nanorc setup

Configurar o realce de sintaxe e a configuração do nano


- **Exemplos**:

Baixar e configurar os arquivos de realce de sintaxe do nano

```sh
x nanorc setup
```

- **Utilização**:

```sh
x nanorc setup
```

### x nanorc tdown

Remover a configuração do nano e os arquivos de realce de sintaxe


- **Exemplos**:

Limpar todos os arquivos de configuração do nano instalados por setup

```sh
x nanorc tdown
```

- **Utilização**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

Atualizar os arquivos de realce de sintaxe do nano para a versão mais recente


- **Exemplos**:

Baixar os arquivos de realce de sintaxe mais recentes

```sh
x nanorc update
```

- **Utilização**:

```sh
x nanorc update
```

### x nanorc ls

Listar os arquivos de realce de sintaxe do nano instalados


- **Exemplos**:

Mostrar todos os arquivos nanorc instalados

```sh
x nanorc ls
```

- **Utilização**:

```sh
x nanorc ls
```

### x nanorc status

Mostrar o status e o conteúdo da configuração do nano


- **Exemplos**:

Mostrar o status de ~/.nanorc e se o estilo x-cmd está habilitado

```sh
x nanorc status
```

- **Utilização**:

```sh
x nanorc status
```