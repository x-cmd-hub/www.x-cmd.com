---
url: /pt-br/mod/htop/cookbook-1.md
---

# x htop - ferramenta de monitoramento do sistema em tempo real

## Instalação rápida e uso do htop

O htop é uma poderosa ferramenta interativa de monitoramento do sistema, capaz de exibir processos e o uso de CPU, memória, disco e rede em tempo real. O módulo `x htop` simplifica o processo de instalação e de uso do htop, permitindo um início rápido mesmo em ambientes onde o htop não está pré-instalado. Ele usa o `pixi` (um gerenciador de pacotes rápido; veja [https://prefix.dev/](https://prefix.dev/) para mais detalhes ou rode `x pixi --help`) para completar a instalação automaticamente em segundo plano.

### Início rápido

```bash
x htop
```

Isso abre uma interface interativa de visualização de processos, que distingue os diferentes tipos de processo por cor, dando a você uma visão clara do uso de recursos do sistema.

Ele instala (se necessário) e inicia o htop automaticamente, exibindo informações de recursos do sistema em tempo real. Você pode usar os comandos internos do htop para navegar e operar, como ordenar processos, ver detalhes de um processo etc.

<!-- ![x htop](/pt-br/image/mod/htop.1.webp) *(A captura de tela deve ser substituída pela imagem real)* -->

### Passar parâmetros direto para o comando original

O `x htop` aceita passar parâmetros direto para o comando htop. Por exemplo, para ver a ajuda do htop:

```bash
x htop -- -h        # Equivalente a rodar o comando `htop -h` direto.
x htop -- -u user   # Mostra só os processos do usuário indicado
```

## Recursos

*   **Interface interativa**: suporta operações com mouse e teclado
*   **Exibição colorida**: mostra de forma intuitiva o uso de CPU e memória
*   **Árvore de processos**: exibe as relações entre processos
*   **Atualizações em tempo real**: renova os dados dinamicamente

::: tip
Na interface do htop:
- Aperte `P` para ordenar por CPU
- Aperte `M` para ordenar por memória
- Aperte `T` para ordenar por tempo de execução
- Aperte `F5` para alternar a visualização em árvore de processos
:::

## Resumo

O módulo `x htop` oferece um jeito simples e prático de usar o htop para monitorar os recursos do sistema. Com o suporte do pixi, ele elimina os passos tediosos de instalar o htop à mão e permite usar direto os comandos do htop e seus parâmetros. Isso faz do `x htop` uma ferramenta de monitoramento de sistema eficiente e fácil de usar.
