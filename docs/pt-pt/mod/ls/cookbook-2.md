---
url: /pt-pt/mod/ls/cookbook-2.md
---

# x ls (2) - Ver informações do sistema

## Ver informações de processos

`x ls :ps` oferece uma aplicação interativa que ajuda o utilizador a ver rapidamente todos os processos em execução no sistema atual e as suas informações básicas (como ID do processo, uso de memória etc.). É adequado para quem precisa de verificar e controlar processos com frequência.

```sh
x ls :ps
```

![x ls :ps 1](/pt-pt/image/mod/ls.2_1.webp)

![x ls :ps 2](/pt-pt/image/mod/ls.2_2.webp)

- Na aplicação interativa:
   - Tu podes usar atalhos de teclado para navegar pelos diferentes processos e ver as informações detalhadas de cada processo.
   - Depois de selecionar um processo e pressionar Enter, um menu de operações rápidas do próximo passo é oferecido, como ver informações detalhadas, encerrar o processo etc.

## Ver informações da CPU

`x ls :cpu` mostra rapidamente a configuração e as informações de status da CPU do sistema atual, incluindo o modelo do processador, o número de núcleos, o número de threads etc.

```sh
x ls :cpu
```

![x ls :cpu](/pt-pt/image/mod/ls.2_3.webp)

## Ver informações de memória virtual

`x ls :mem` exibe o uso de memória virtual do sistema atual, incluindo memória total, memória usada, memória livre e outros indicadores.

```sh
x ls :mem
```

![x ls :mem](/pt-pt/image/mod/ls.2_4.webp)

---
[Mais] Se quiser saber mais sobre o módulo ls, visita o site oficial do x-cmd - x-cmd.com/mod/ls
