---
url: /pt-br/mod/btop/cookbook-1.md
---

# x btop - Monitoramento de recursos do sistema em tempo real

## Introdução

O módulo `x btop` oferece uma forma prática de monitorar os recursos do seu sistema, incluindo CPU, memória, disco, rede e processos. Ele prioriza o uso do comando `btop` instalado localmente. Se o `btop` não estiver instalado no seu sistema, o `x btop` baixa e executa automaticamente via `pixi` (Linux/macOS) ou `scoop` (Windows), sem exigir instalação manual e sem afetar o ambiente do seu sistema.


## Início rápido

Basta rodar o comando a seguir para iniciar o `btop`:

::::ul
:::li Iniciar o `x btop`

```bash
x btop
```
:::
::::

Isso inicia o `btop` e exibe o uso dos recursos do sistema em tempo real. Você pode interagir com o `btop` pelo mouse ou pelo teclado para ver informações mais detalhadas.


### Rodar comandos do btop diretamente

Você pode passar argumentos diretamente ao `btop` usando o parâmetro `--`:

::::ul
:::li Passar flags ao `btop` com `--`

```bash
x btop -- -h  # Equivalente a rodar btop -h, mostra a informação de ajuda
```
:::
::::

Isso permite que você use todos os recursos e opções do `btop`.


### Melhorias futuras

Planejamos adicionar mais recursos no futuro, como:

::::ul
:::li **Configuração personalizada:** permitir que o usuário personalize a exibição e os parâmetros do `btop`.
:::
:::li **Exportação de dados:** exportar os dados de monitoramento do `btop` para arquivos.
:::
::::

## Integração com outras ferramentas

O `x btop` se integra perfeitamente com outros módulos do `x-cmd`. Por exemplo, você pode combinar a saída do `x btop` com outras ferramentas para criar soluções de monitoramento e análise mais poderosas.


## Resumo

O `x btop` oferece uma forma simples, mas poderosa, de monitorar os recursos do seu sistema. Tenha o `btop` instalado ou não, você pode usá-lo facilmente para obter informações do sistema em tempo real. Convidamos você a experimentar o `x btop` e explorar seus recursos.
