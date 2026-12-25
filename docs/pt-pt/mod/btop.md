---
url: /pt-pt/mod/btop.md
---
# x btop

btop (https://github.com/aristocratos/btop) é um monitor de recursos que mostra

a utilização e estatísticas do processador, memória, discos, rede e processos.

Este módulo dá prioridade ao comando btop local. Se não estiver disponível,

é descarregado e executado via pixi (Linux/macOS) sem instalação,

sem afetar o teu ambiente. No Windows, é instalado via scoop.



Principais funcionalidades para análise de memória:
- Predefinição 1: vista centrada nos processos com memória detalhada por processo
- Filtro interativo: filtrar processos por nome ou PID
- Ordenar por memória: prime 'm' para ordenar por utilização de memória
- Atalhos de teclado: 'p' / 'Shift+p' para alternar entre 4 vistas predefinidas
- Painel de ajuda: prime '?' para ver todos os atalhos de teclado


::: tip 【Mudança rápida entre as vistas predefinidas do btop】
O btop oferece 4 vistas predefinidas, que podes alternar assim:


1. Iniciar com uma vista predefinida: x btop -p &lt;num&gt;

   -p 0: vista padrão (todos os recursos)

   -p 1: vista centrada nos processos (ideal para análise de memória)

   -p 2: vista centrada na CPU

   -p 3: vista centrada na rede


2. Alternância durante a execução:
   - Prime 'p': predefinição seguinte
   - Prime 'Shift+p': predefinição anterior



【Boas práticas para análise de memória】


1. Inicia com: x btop -p 1 (vista centrada nos processos)
2. Prime 'm' para ordenar por utilização de memória
3. Filtra por nome de processo (por exemplo, 'chrome')
4. Prime '?' para mais atalhos



Atalhos comuns:

  m     - Ordenar por memória

  c     - Ordenar por CPU

  n     - Ordenar por nome do processo

  /     - Filtro de pesquisa

  f     - Congelar atualizações

  ?     - Painel de ajuda

  q     - Sair
:::


## Exemplos

Iniciar o btop para ver os recursos do sistema em tempo real

```sh
x btop
```

Iniciar com a vista centrada nos processos (a melhor para análise de memória)

```sh
x btop -p 1
```

Mostrar a ajuda do btop

```sh
x btop -- -h
```

Iniciar com a vista predefinida centrada na CPU

```sh
x btop -- --preset 2
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x btop --](/pt-pt/mod/btop/--.md) | Executar diretamente o comando 'btop' |
