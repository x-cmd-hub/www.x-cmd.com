---
url: /pt-br/mod/btop.md
---
# x btop

btop (https://github.com/aristocratos/btop) é um monitor de recursos que mostra

uso e estatísticas de processador, memória, discos, rede e processos.

Este módulo prioriza o comando btop local. Se ele não estiver disponível,

ele será baixado e executado via pixi (Linux/macOS) sem instalação,

sem afetar seu ambiente. No Windows, é instalado via scoop.



Principais recursos para análise de memória:
- Predefinição 1: visão centrada em processos com memória detalhada por processo
- Filtro interativo: filtrar processos por nome ou PID
- Ordenar por memória: pressione 'm' para ordenar por uso de memória
- Atalhos de teclado: 'p' / 'Shift+p' para alternar entre 4 visões predefinidas
- Painel de ajuda: pressione '?' para ver todos os atalhos de teclado


::: tip 【Troca rápida entre as visões predefinidas do btop】
O btop oferece 4 visões predefinidas, alternáveis assim:


1. Iniciar com visão predefinida: x btop -p &lt;num&gt;

   -p 0: visão padrão (todos os recursos)

   -p 1: visão centrada em processos (ideal para análise de memória)

   -p 2: visão centrada na CPU

   -p 3: visão centrada na rede


2. Alternância em tempo de execução:
   - Pressione 'p': próxima predefinição
   - Pressione 'Shift+p': predefinição anterior



【Boas práticas para análise de memória】


1. Inicie com: x btop -p 1 (visão centrada em processos)
2. Pressione 'm' para ordenar por uso de memória
3. Filtre por nome de processo (por exemplo, 'chrome')
4. Pressione '?' para mais atalhos



Atalhos comuns:

  m     - Ordenar por memória

  c     - Ordenar por CPU

  n     - Ordenar por nome do processo

  /     - Filtro de pesquisa

  f     - Congelar atualizações

  ?     - Painel de ajuda

  q     - Sair
:::


## Exemplo

Iniciar o btop para ver os recursos do sistema em tempo real

```sh
x btop
```

Iniciar com a visão centrada em processos (melhor para análise de memória)

```sh
x btop -p 1
```

Mostrar a ajuda do btop

```sh
x btop -- -h
```

Iniciar com a visão predefinida centrada na CPU

```sh
x btop -- --preset 2
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x btop --](/pt-br/mod/btop/--.md) | Executar diretamente o comando 'btop' |
