---
url: /pt-pt/mod/mac/cookbook-2.md
---

# Isolamento por sandbox para ClaudeCode / OpenClaw - Guia de sandbox do x-cmd

Quando tu executas assistentes de programação com IA como ClaudeCode ou OpenClaw no teu Mac, eles executam vários comandos — scripts fornecidos pelo utilizador, ferramentas de terceiros e código gerado pela IA. O isolamento por sandbox é essencial para impedir que a **IA executa comandos errados** (como `rm -rf /`) e que **scripts maliciosos roubem dados** (chaves SSH, credenciais de nuvem).

O `x mac sb` envolve o `sandbox-exec` nativo do macOS para oferecer conjuntos de regras e um controlo de permissões refinado, permitindo que assistentes de programação com IA executem comandos seguindo o **princípio do menor privilégio**.

## Início rápido

### Bloquear o acesso a diretórios sensíveis

```bash
# Bloquear o acesso do claude às chaves SSH, à Library etc.
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/Library" claude
```

### Impedir que a IA apaga o histórico do repositório

```bash
# Impedir que o claude escreve em ~/project/.git para evitar a exclusão acidental do histórico do repositório
x mac sb -9 -d w:~/project/.git claude
```

### Executar scripts com privilégios mínimos

```bash
# Permitir apenas a leitura no diretório ~/project
x mac sb -0 -a r:~/project -a x:/bin/bash bash ~/project/script.sh

# Desativar o acesso à rede
x mac sb -9 --no-net curl --head https://x-cmd.com
```

## Por que usar sandbox?

Assistentes de programação com IA enfrentam dois riscos principais:

1. **Alucinação da IA ou envenenamento**: executar comandos errados como `rm -rf /`, ou ser manipulado por injeções de prompt
2. **Scripts maliciosos**: enviar dados do utilizador na surdina, ler chaves SSH ou credenciais de nuvem

O `x mac sb` estabelece uma fronteira de segurança por meio do mecanismo sandbox-exec, contendo qualquer problema no menor escopo possível.

## Casos de uso

### Caso 1: bloquear o acesso a diretórios sensíveis

**Cenário**: quando o ClaudeCode executa tarefas, ele pode tentar aceder às tuas chaves SSH, credenciais de nuvem e outros dados sensíveis.

**Solução**: bloquear o acesso a diretórios sensíveis

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" -d "$HOME/.kube" claude
```

Isso permite que o ClaudeCode leia e grave ficheiros do projeto normalmente, mas impede o acesso às chaves SSH e às credenciais de nuvem.

### Caso 2: bloquear a exclusão de ficheiros importantes

**Cenário**: tu pedes ao ClaudeCode para limpar o projeto e a IA se prepara para apagar o diretório `.git` por engano.

**Solução**: bloquear a exclusão de diretórios específicos

```bash
x mac sb -9 -d w:~/project/.git claude
```

Agora, mesmo que a IA execute `rm -rf .git`, a operação falha e tu não perdes o histórico de versões.

## Perguntas frequentes

### Q: Bloquear completamente o acesso à rede afeta o uso normal ao executar o ClaudeCode?

Sim, afeta. O ClaudeCode precisa de ligações de rede para se comunicar com o backend. Se o acesso à rede for totalmente desativado, a IA não vai conseguir funcionar.

Recomenda-se usar o **modo denylist**: usa `-9` para permitir tudo por defeito e então bloqueie apenas os diretórios sensíveis:

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" claude
```

### Q: Como impedir que a IA execute operações de escrita destrutivas?

Usa `-d w:directory` para bloquear a escrita em diretórios específicos. Por exemplo, permite apenas a leitura no diretório do projeto e bloqueie a escrita:

```bash
x mac sb -9 -d w:~/project claude
```

### Q: Qual a diferença entre o conjunto de regras -9 e o -0?

- `-9`: permite tudo por defeito, usa `-d` para negar individualmente (modo denylist, adequado para a maioria dos cenários)
- `-0`: nega tudo por defeito, usa `-a` para permitir individualmente (modo lista de permitidos, para requisitos de alta segurança)

### Q: Conjuntos de regras e opções de permissão podem ser usados juntos?

Sim. Os conjuntos de regras fornecem as permissões básicas e as opções de permissão ajustam por cima. Por exemplo:

```bash
x mac sb -3 -a ~ bash -c 'ls ~'
```

O conjunto de regras `-3` fornece as permissões básicas e `-a ~` concede acesso adicional ao diretório home.

### Q: Como ver a configuração de sandbox gerada para depuração?

Usa `--dryrun` para apenas imprimir a configuração sem executar, ou `--pp` para imprimir a política completa:

```bash
x mac sb --dryrun -9 -d "$HOME/.ssh" claude
```
