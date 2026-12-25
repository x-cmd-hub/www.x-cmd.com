---
url: /pt-pt/mod/retry/cookbook-1.md
---

# x retry - Ferramenta de repetição de comandos

Ao escrever scripts, é comum encontrar situações em que comandos falham por causa de oscilações de rede, recursos insuficientes ou outros motivos. Se esses comandos forem etapas críticas, o fluxo seguinte do script acaba a ser afetado. O comando `x retry` oferece uma forma simples e poderosa de repetir esses comandos que falharam, aumentando a robustez e a fiabilidade dos scripts.

## Por que tu precisas de repetição de comandos?

::::ul
:::li Oscilações de rede
Ao aceder servidores remotos ou APIs, a instabilidade da rede pode causar interrupções de ligação ou timeouts de requisição
:::

:::li Contenção de recursos
Em ambientes de alta concorrência, certos recursos podem estar ocupados por outros processos, fazendo o comando falhar
:::

:::li Falhas temporárias
Certos serviços ou componentes podem ter falhas breves, impedindo que os comandos sejam executados normalmente
:::
::::

Com o `x retry`, podemos repetir automaticamente esses comandos que falharam, evitando que os scripts sejam interrompidos por erros esporádicos.

::: warning
Como o `x retry` é um módulo escrito em shell, comparado às implementações binárias, ele consegue repetir comandos escritos como funções posix shell; no entanto, para funções definidas por alias, ou quando o x-cmd executa como comando externo em shells não-posix, a situação fica um pouco mais complexa
:::

## Uso básico do `x retry`

O `x retry` oferece as seguintes opções comuns para controlar o comportamento de repetição:

::::ul
:::li `-i|--interval <seconds>`
Define o intervalo de repetição em segundos. A predefinição é 5 segundos
:::

:::li `-m|--max <max retry>`
Define o número máximo de repetições. A predefinição é -1, ou seja, repetições ilimitadas. Se definido como 3, contando a primeira execução, ele tenta até 3 vezes
:::
::::

**Exemplo:**

Suponha que precisamos repetir o comando `ls /nonexistent` até ele ter sucesso:

```sh
x retry ls /nonexistent
```

O `x retry` vai repetir continuamente o comando `ls /nonexistent` com intervalos de 5 segundos por defeito até o comando ter sucesso (retornar o código de saída 0).

```sh
x retry -i 2 -m 3 ls /nonexistent
```

Repete o comando `ls /nonexistent` com intervalos de 2 segundos, tentando até 3 vezes.

## Observações

### Evita loops infinitos

Se um comando nunca pode ter sucesso, o `x retry` pode cair num loop infinito. Por isso, é recomendado definir um número máximo de repetições para evitar essa situação.

::: info
Por defeito usamos repetições ilimitadas por três motivos:
1. Não encontramos uma contagem máxima de repetições aplicável a todos os cenários.
2. Para cenários de uso interativo, a maioria dos utilizadores primeiro usa o retry, observa por um tempo e então opta por sair com ctrl-c; ou sai por um tempo e depois confere os resultados. Nos dois casos, talvez os utilizadores nem precisem definir e pensar em contagens de repetição; esse uso tem a menor carga cognitiva; naturalmente, assumimos que os utilizadores são racionais e não vão repetir continuamente comandos perigosos.
3. Além disso, para programação de scripts, se os utilizadores não esperam repetições ilimitadas, eles devem definir explicitamente a contagem máxima de repetições em vez de depender do comportamento padrão do módulo, para evitar possíveis problemas de compatibilidade. Definimos repetições ilimitadas por defeito para fazer com que os utilizadores especifiquem claramente a contagem máxima de repetições em ambientes de chamada de scripts.
:::

### Idempotência dos comandos

Garante que o comando a ser repetido seja idempotente — ou seja, que executá-lo várias vezes produza o mesmo resultado que executá-lo uma vez. Caso contrário, podem ocorrer efeitos colaterais inesperados.

## Resumo

O `x retry` é uma ferramenta simples e poderosa de repetição de comandos que nos ajuda a aumentar a robustez e a fiabilidade dos scripts. Configurando de forma razoável os intervalos e as contagens máximas de repetição, podemos lidar facilmente com vários erros esporádicos e garantir que os scripts sejam executados sem problemas.
