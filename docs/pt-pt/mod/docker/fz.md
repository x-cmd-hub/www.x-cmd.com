---
url: /pt-pt/mod/docker/fz.md
---
# x docker fz

Interface interativa de gestão do Docker baseada no fzf, que permite acesso rápido a contentores e imagens


::: tip
- ctrl-w: Alternar a quebra de linha na pré-visualização
- ctrl-r: Alterar o tamanho da pré-visualização ou ocultá-la
- ctrl-s/tab: Alternar a vista (imagens/contentores)
- enter: Abrir o menu de ações
:::


## Exemplos

Abrir uma interface interativa para navegar e gerir os contentores em execução

```sh
x docker fz
```

Abrir uma interface interativa para ver as imagens locais e realizar ações como remover ou executar

```sh
x docker fz img
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover |
| [x docker fz ps](#x-docker-fz-ps) | Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect |


### x docker fz img

Explora e seleciona interativamente as imagens Docker locais para ações como executar ou remover


- **Utilização**:

```sh
x docker fz img
```

### x docker fz ps

Lista interativamente os contentores em execução e executa ações comuns como exec, stop ou inspect


- **Utilização**:

```sh
x docker fz ps
```