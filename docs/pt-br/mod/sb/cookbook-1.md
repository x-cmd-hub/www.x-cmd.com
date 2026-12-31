---
url: /pt-br/mod/sb/cookbook-1.md
---

# x sb - Prática e aplicação do sandbox multiplataforma de privilégio mínimo

No desenvolvimento e na operação de software modernos, segurança e isolamento são dois temas inevitáveis. Seja desenvolvedores front-end depurando scripts ou engenheiros back-end executando comandos desconhecidos em ambientes de produção, sempre precisamos de um meio para **limitar as fronteiras de privilégio dos programas**, impedindo acessos acidentais ou maliciosos a redes, sistemas de arquivos ou terminais.

Normalmente, os desenvolvedores usam **contêineres Docker** para conseguir isolamento de ambiente, mas o Docker é essencialmente uma tecnologia de virtualização pesada, Zed demais para executar temporariamente scripts pequenos ou comandos de uso único. Por outro lado, linguagens modernas como **Deno** já têm modelos de sandbox com "autorização sob demanda" embutidos, mas eles são limitados a ecossistemas específicos e não têm universalidade.

::: info
O x sb foi desenhado para esse cenário. Ele é um executor de sandbox multiplataforma de privilégio mínimo que funciona no macOS e no Linux, oferecendo isolamento seguro para qualquer comando ou script. Sua filosofia de design é: conceder aos programas apenas os privilégios mínimos necessários para concluir as tarefas, evitando "acesso com privilégios excessivos"
:::

## Cenários de aplicação prática e exemplos

Abaixo estão exemplos típicos de uso do `x sb` combinados com operações reais e trabalho de desenvolvimento.

### 1. Bloquear scripts maliciosos ou desconhecidos de acessar a rede

Ao rodar scripts de terceiros em ambientes de produção, a maior preocupação é a exfiltração de dados. Com o `x sb`, você bloqueia o acesso à rede com um comando:

```bash
x sb airrun python suspicious.py
```

Mesmo que o script contenha `requests.get()` ou comandos `curl`, eles serão interceptados pelo sandbox.

### 2. Auditar o comportamento de acesso a arquivos do script em modo somente leitura

Ao testar uma ferramenta nova, podemos nos preocupar que ela escreva em arquivos do sistema. Nesse caso, você pode usar o `editrun`:

```bash
x sb editrun bash install.sh
```

Se o script tentar executar `touch /etc/test.conf` ou `rm -rf /tmp/*`, a operação vai falhar. Isso é especialmente útil em auditorias de segurança ou ambientes de CI/CD.

### 3. Rodar ferramentas de desenvolvimento dentro de fronteiras de segurança

Às vezes queremos que os scripts leiam arquivos do projeto, mas não acessem todo o sistema. Por exemplo, rodar ferramentas de verificação de código em projetos front-end:

```bash
x sb --pwd eslint .
```

Nesse momento, o ESLint só pode acessar o diretório atual e não consegue ler o Home do usuário nem outros caminhos sensíveis.

### 4. Restringir o acesso do comando ao diretório Home

Alguns comandos podem ler implicitamente `~/.ssh` ou `~/.gitconfig`. Controlando o `--home`, podemos gerenciar as permissões com precisão:

```bash
# Permitir acesso ao home
x sb --home git status

# Negar acesso ao home
x sb git status
```

Isso evita o vazamento acidental de chaves SSH dentro do sandbox.

### 5. Alternativa ao uso leve do Docker

Para tarefas pontuais, usar o Docker é pesado demais. O `x sb` pode substituir algumas necessidades leves. Por exemplo, rodar comandos temporariamente com todas as escritas na rede e no sistema de arquivos bloqueadas:

```bash
x sb stdiorun node -e "console.log(process.platform)"
```

::: tip
Comparado ao `docker run --rm ...`, essa abordagem é mais direta e eficiente
:::

## Princípios de design e implementação por plataforma

O `x sb` se vale dos mecanismos de segurança de cada plataforma:

::::ul
:::li macOS
Baseado em `sandbox-exec`, gerando dinamicamente arquivos de perfil temporários. Cada vez que um comando é executado, um perfil de regras minimizado é carregado, restringindo o acesso dos processos a redes, sistemas de arquivos e TTYs
:::

:::li Linux
Usa `pledge` para simular um ambiente de runtime de privilégio mínimo, controlando o escopo das chamadas de sistema para obter efeitos semelhantes
:::

:::li Fallback multiplataforma
Para sistemas não suportados, você pode definir a variável de ambiente `___X_CMD_SB_RUN_ANYWAY=1` para pular o mecanismo de sandbox, mas isso sacrifica parte da proteção de segurança e só é adequado para testes
:::
::::

Essa implementação significa que o `x sb` não depende de contêineres, não exige um daemon, tem um custo de chamada extremamente baixo, **quase tão leve quanto rodar comandos diretamente**.

## Modelo de privilégios e controle de parâmetros

O `x sb` se inspira na filosofia de privilégios do Deno, controlando as fronteiras de capacidade por meio de parâmetros explícitos:

::::ul
:::li `--net`
Permitir acesso à rede
:::

:::li `--tty`
Permitir TTY interativo
:::

:::li `--pwd`
Permitir acesso ao diretório de trabalho atual
:::

:::li `--home`
Permitir acesso ao diretório Home do usuário
:::

:::li `--ws`
Permitir acesso ao diretório do workspace (o caminho mais próximo que contenha `.x-cmd`)
:::

:::li `--all`
Permitir todo o acesso ao sistema de arquivos
:::

:::li `--allrx`
Permitir apenas leitura e execução no sistema de arquivos
:::
::::

Esse design permite que os usuários abram permissões de maneira **whitelist**, garantindo que os scripts rodem com isolamento mínimo por padrão.

## Modos de subcomando

Para se ajustar melhor aos cenários de uso reais, o `x sb` também oferece três modos predefinidos:

::::ul
:::li `airrun`
Permite acesso ao sistema de arquivos local e ao TTY, mas bloqueia o acesso à rede
:::

:::li `editrun`
Modo somente leitura, bloqueia todas as operações de escrita e exclusão no sistema de arquivos
:::

:::li `stdiorun`
Modo mais restrito, mantém apenas a entrada e a saída padrão, bloqueia a rede e as modificações no sistema de arquivos
:::
::::

Esses modos permitem que os usuários selecionem rapidamente ambientes de isolamento típicos sem combinar manualmente os parâmetros.

## Equilíbrio entre segurança e eficiência

O `x sb` não foi desenhado para substituir o Docker, mas como uma **ferramenta auxiliar de segurança leve**. Suas vantagens incluem:

- **Overhead baixo**: sem imagens, sem daemon, latência de inicialização mínima
- **Multiplataforma**: funciona tanto no macOS quanto no Linux
- **Privilégios mínimos**: negar tudo por padrão, autorização explícita
- **Flexível**: tanto parametrização granular quanto modos predefinidos disponíveis

Em fluxos de trabalho DevOps, ele é bem adequado para:

- Auditar scripts de terceiros
- Testar ferramentas novas
- Proteger ambientes de CI/CD
- Impedir que comandos tenham acesso com privilégios excessivos aos dados do usuário

## Resumo

O `x sb` oferece aos desenvolvedores um **mecanismo simples, universal e de baixo custo de execução em sandbox**. Ele herda a filosofia de privilégios do Deno e combina os conceitos de isolamento do Docker, mas os implementa de uma forma mais leve.

No trabalho diário de desenvolvimento e operação, o `x sb` pode servir como uma "camada de seguro" de segurança: mesmo que um script tenha problemas, os riscos podem ser minimizados dentro do isolamento de privilégios.

Para equipes que buscam equilibrar **segurança, eficiência e compatibilidade multiplataforma**, o `x sb` é sem dúvida uma ferramenta que vale a pena adicionar à caixa de ferramentas.
