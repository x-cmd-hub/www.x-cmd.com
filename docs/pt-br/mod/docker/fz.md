---
url: /pt-br/mod/docker/fz.md
---
# x docker fz

Interface interativa de gerenciamento do Docker baseada no fzf, permitindo acesso rápido a contêineres e imagens


::: tip
- ctrl-w: Alternar a quebra de linha na visualização
- ctrl-r: Alterar o tamanho da visualização ou ocultá-la
- ctrl-s/tab: Alternar a visão (imagens/contêineres)
- enter: Abrir o menu de ações
:::


## Exemplo

Abrir uma interface interativa para navegar e gerenciar os contêineres em execução

```sh
x docker fz
```

Abrir uma interface interativa para ver as imagens locais e executar ações como remover ou executar

```sh
x docker fz img
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker fz ps](#x-docker-fz-ps) | Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect |


### x docker fz img

Explore e selecione interativamente as imagens Docker locais para ações como executar ou remover


- **Uso**:

```sh
x docker fz img
```

### x docker fz ps

Lista interativamente os contêineres em execução e execute ações comuns como exec, stop ou inspect


- **Uso**:

```sh
x docker fz ps
```