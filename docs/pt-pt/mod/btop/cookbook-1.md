---
url: /pt-pt/mod/btop/cookbook-1.md
---

# x btop - Monitorização de recursos do sistema em tempo real

## Introdução

O módulo `x btop` oferece uma forma prática de monitorizar os recursos do teu sistema, incluindo CPU, memória, disco, rede e processos. Ele prioriza o uso do comando `btop` instalado localmente. Se o `btop` não estiver instalado no teu sistema, o `x btop` descarrega e executa automaticamente via `pixi` (Linux/macOS) ou `scoop` (Windows), sem exigir instalação manual e sem afetar o ambiente do teu sistema.


## Início rápido

Basta executar o comando a seguir para iniciar o `btop`:

::::ul
:::li Iniciar o `x btop`

```bash
x btop
```
:::
::::

Isso inicia o `btop` e exibe o uso dos recursos do sistema em tempo real. Tu podes interagir com o `btop` pelo rato ou pelo teclado para ver informações mais detalhadas.


### Executar comandos do btop diretamente

Tu podes passar argumentos diretamente ao `btop` usando o parâmetro `--`:

::::ul
:::li Passar flags ao `btop` com `--`

```bash
x btop -- -h  # Equivalente a executar btop -h, mostra a informação de ajuda
```
:::
::::

Isso permite que tu uses todos os recursos e opções do `btop`.


### Melhorias futuras

Planeamos adicionar mais recursos no futuro, como:

::::ul
:::li **Configuração personalizada:** permitir que o utilizador personaliza a exibição e os parâmetros do `btop`.
:::
:::li **Exportação de dados:** exportar os dados de monitorização do `btop` para ficheiros.
:::
::::

## Integração com outras ferramentas

O `x btop` integra-se perfeitamente com outros módulos do `x-cmd`. Por exemplo, tu podes combinar a saída do `x btop` com outras ferramentas para criar soluções de monitorização e análise mais poderosas.


## Resumo

O `x btop` oferece uma forma simples, mas poderosa, de monitorizar os recursos do teu sistema. Fica com o `btop` instalado ou não, tu podes usá-lo facilmente para obter informações do sistema em tempo real. Convidamos tu a experimentar o `x btop` e explorar os teus recursos.
